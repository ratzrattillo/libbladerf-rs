[![Crates.io](https://img.shields.io/crates/v/libbladerf-rs.svg)](https://crates.io/crates/libbladerf-rs)
[![Documentation](https://docs.rs/libbladerf-rs/badge.svg)](https://docs.rs/libbladerf-rs)
[![License](https://img.shields.io/crates/l/libbladerf-rs.svg)](https://github.com/ratzrattillo/libbladerf-rs#license)
[![Build Status](https://github.com/ratzrattillo/libbladerf-rs/workflows/CI/badge.svg)](https://github.com/ratzrattillo/libbladerf-rs/actions)
[![Downloads](https://img.shields.io/crates/d/libbladerf-rs.svg)](https://crates.io/crates/libbladerf-rs)

Pure Rust driver for the Nuand BladeRF1 (x40/x115) SDR, with early BladeRF2
(xA4/xA5/xA9) support in progress. No C libbladeRF dependency.
USB transport via [nusb]. Supports Windows, macOS, Linux, Android (via file
descriptor) and WebUSB (`wasm32-unknown-unknown`). Every I/O method can be
used synchronously or asynchronously.

Requires Rust 1.88.0 or newer.

The current development API targets the coordinated 0.6 migration; package
metadata remains 0.5.2 until release. See [MIGRATION.md](MIGRATION.md).

[nusb]: https://github.com/kevinmehall/nusb
[libbladeRF]: https://github.com/Nuand/bladeRF

## Feature flags

| Flag        | Default | Effect                                  |
|-------------|---------|-----------------------------------------|
| `bladerf1`  | yes     | BladeRF1 support (x40/x115)            |
| `bladerf2`  | no      | BladeRF2 support — **early, device identification only** |
| `xb100`     | yes     | XB-100 LED expansion board (requires `bladerf1`) |
| `xb200`     | yes     | XB-200 transverter board (requires `bladerf1`) |
| `xb300`     | yes     | XB-300 amplifier board (requires `bladerf1`) |
| `smol`      | no      | nusb `smol` integration (`blocking` thread pool) |
| `tokio`     | no      | nusb `tokio` integration (`spawn_blocking`)     |
| `serde`     | no      | DC calibration table JSON load/save and serde derives |

Exactly like every nusb-based driver, one of `smol`/`tokio` is required on
native targets to `.await`: nusb resolves device open, interface claim,
alternate-setting switches and clear-halt through the selected runtime's
blocking pool. Neither is a default feature, and neither is needed for the
blocking `.wait()` path or on wasm32. If both are enabled nusb uses `smol`.

The expansion boards exist only for the BladeRF1, so `xb100`/`xb200`/`xb300`
require `bladerf1`: enabling one without it is a compile error (e.g.
`--no-default-features --features bladerf2,xb200`). They no longer enable
`bladerf1` implicitly; with `default-features = false`, list `bladerf1`
explicitly (`features = ["bladerf1", "xb200"]`).

## Usage

The device is accessed through **session types** that switch the FX3 USB alternate
setting and borrow `&mut NiosCore`. The borrow checker enforces exclusive access
at compile time.

### Session types

| Session | USB alt setting | Capabilities |
|---------|----------------|--------------|
| `RfLinkSession` | RfLink (0x01) | Tuning, gain, sample rate, bandwidth, streaming, expansion boards, triggers, loopback, corrections |
| `FlashSession` | SpiFlash (0x02) | SPI flash erase/write/verify, calibration region access |
| `ConfigSession` | Config (0x03) | FPGA loading, device configuration |

`FlashSession` and `ConfigSession` return `Error::StreamsActive` while any stream
owns an endpoint, including prepared and stopped streams. Close streams before
switching modes. An abandoned active stream requires connection recovery.

### Sync or async

Every I/O method returns an [`nusb::MaybeFuture`] (re-exported as
`libbladerf_rs::MaybeFuture`). Call `.wait()` to block the current thread, or
`.await` it from async code. `.wait()` needs no runtime feature; `.await`
requires enabling one of the `smol` or `tokio` features (neither is enabled by
default):

```rust,ignore
use libbladerf_rs::MaybeFuture;
use libbladerf_rs::bladerf1::{BladeRf1, RxStream, TuningMode};
use libbladerf_rs::Channel;

// Blocking (native targets only)
let mut dev = BladeRf1::from_first().wait()?;
let mut rf = dev.rf_link_session().wait()?;
rf.initialize(false).wait()?;
rf.set_frequency(Channel::Rx, 915_000_000, TuningMode::Fpga).wait()?;
let mut rx = RxStream::builder(&mut rf).build().wait()?;
rx.start(&mut rf).wait()?;
let buffer = rx.read(Some(std::time::Duration::from_secs(1))).wait()?;
rx.recycle(buffer);
rx.close(&mut rf).wait()?;
dev.close().wait()?;

// Async — identical calls, `.await` instead of `.wait()`
let mut dev = BladeRf1::from_first().await?;
let mut rf = dev.rf_link_session().await?;
rf.initialize(false).await?;
let mut rx = RxStream::builder(&mut rf).build().await?;
rx.start(&mut rf).await?;
let buffer = rx.read(None).await?;
rx.recycle(buffer);
rx.close(&mut rf).await?;
dev.close().await?;
```

The crate mirrors [nusb]'s semantics exactly: transfers are real futures
completed by nusb's event thread, and the handful of blocking syscalls (device
open, interface claim, alternate-setting switch, clear halt) are offloaded
through nusb's `smol` or `tokio` integration (opt-in; neither is a default
feature). With `smol` both `.wait()` and `.await` work under any executor.
With `tokio` instead, `.await` must run inside a tokio runtime; `.wait()` works
anywhere (the crate enters a private runtime context for callers outside tokio).

Streaming timeouts (`RxStream::read`, `TxStream::get_buffer`,
`TxStream::wait_completion`) apply to the blocking path only. The awaited
futures ignore the timeout argument and retain pending transfers when cancelled,
so wrap them in your executor's timeout
(`tokio::time::timeout`, `gloo_timers`, ...) if you need a deadline.
RX reads deliver every completion in order; TX completion waits drain the queued
transfers. No ordinary RX read discards completed buffers.

### Config GPIO

`config_gpio_read` and `config_gpio_write` use `bladerf1::GpioFlags`.
`config_gpio_modify` takes a closure that mutates `&mut GpioFlags` in place:

```rust
use libbladerf_rs::bladerf1::{GpioFlags, RfLinkSession};

async fn enable_agc(rf: &mut RfLinkSession<'_>) -> libbladerf_rs::Result<()> {
    rf.config_gpio_modify(|gpio| gpio.set(GpioFlags::AGC_ENABLE, true))
        .await
}
```

When migrating raw GPIO code, construct values with `GpioFlags::from_bits_retain(raw)`
and read the underlying word with `.bits()`. The type retains all 32 bits,
including unnamed bits and selector fields. The session normalizes the DMA bit
for the USB speed and checks stream claims before writing.

The numeric GPIO aliases have been removed:

| Removed constant | Replacement |
|---|---|
| `BLADERF_GPIO_FEATURE_SMALL_DMA_XFER` | `GpioFlags::SMALL_DMA_XFER` |
| `BLADERF_GPIO_PACKET` | `GpioFlags::PACKET` |
| `BLADERF_GPIO_TIMESTAMP` | `GpioFlags::TIMESTAMP` |
| `BLADERF_GPIO_TIMESTAMP_DIV2` | `GpioFlags::TIMESTAMP_DIV2` |
| `BLADERF_GPIO_8BIT_MODE` | `GpioFlags::EIGHT_BIT_MODE` |
| `BLADERF_GPIO_HIGHLY_PACKED_MODE` | `GpioFlags::HIGHLY_PACKED_MODE` |

The low GPIO bits are `LMS_RESET_N`, `LMS_RX_ENABLE`, and `LMS_TX_ENABLE`.
Their combination is `0x07`; setting `LMS_RESET_N` releases active-low reset.
The initialization value `0x57` also selects `Band::Low` for RX and TX.
These assignments follow the hosted FPGA's `nios_gpo_t` packing in
`resources/bladeRF/hdl/fpga/platforms/bladerf/vhdl/bladerf_p.vhd`.

### Flags and encoded selections

`protocol::nios::NiosPktFlags` combines operation and response-status bits.
Replace `NiosPktFlags::Write` with `NiosPktFlags::WRITE` and
`NiosPktStatus::Success` with `NiosPktFlags::SUCCESS`. Read requests use
`NiosPktFlags::empty()`. `NiosPkt::flags()` returns the complete flag byte,
including status and unnamed bits: test direction with `.contains(NiosPktFlags::WRITE)`.
Use `from_bits_retain` and `bits` for raw byte conversion.

`RxMux`, `SampleFormat`, `Band`, `Tune`, `TriggerRole`, `Xb200Filter`,
`Xb200Path`, `LpfMode`, amplifier selections, and `SmbMode` represent mutually
exclusive choices. Even the power-of-two `RxMux` values select one source;
combining them is invalid.
Register fields for these selections use named masks and typed operations.
Direct `set_filterbank_mux` calls accept physical filter selections; use
`xb200_set_filterbank` for automatic modes.

The legacy `LMS_FREQ_FLAGS_*`, `LMS_FREQ_XB_200_ENABLE`,
`LMS_FREQ_XB_200_MODULE_RX`, and `LBEN_*` constants have also been removed.
Use the board tuning and loopback APIs with `QuickTune`, `Band`, `Tune`, and
`Loopback`; their register flags are internal.

LMS clock enables, module power controls, filter enable/bypass, and DC
calibration reset/load/start/status bits use internal register-specific flags.
Their names follow the register maps in
`resources/bladerf1_hardware_datasheets/markdown/lms6002d/LMS6002Dr2-Programming-and-Calibration-Guide-1_1r5.md`.
For example, register `0x09`'s `0x05` enables the TX and RX DSM clocks;
calibration-control `0x08` releases reset, while `0x10` loads a value and
`0x20` starts calibration. Charge-pump currents, gain codes, and bandwidth
settings are encoded numeric fields, with named masks and preset values.
Si5338 input and divider selections likewise follow `Si5338-RM.md`; the
P2 input selector spans registers 28 and 30, so register 28 bit 5 is a field fragment.

### Stream lifecycle and recovery

- `build()` validates/claims an endpoint, clears halt, and allocates the pool.
- `start()` configures the shared format and enables the module; RX submits buffers.
- `stop()` drains and disables the direction, retaining the endpoint and pool.
- `close()` releases the endpoint after confirmed teardown. Compatible duplex
  peers keep their shared format until the last user stops.

Keep streams after an interrupted start/stop/close and retry the operation with a
session from the same device. A timeout is not evidence of USB completion.
`shutdown(&mut self)` provides the same retryable ownership for device shutdown;
`close(self)` is a consuming convenience. See the migration guide for recovery
boundaries, strict flash inputs, and typed calibration/retune results.

### Metadata

Use `rx.metadata_layout()?.messages(&buffer)?` to visit each timestamped SC16
message. Every message has its own 16-byte little-endian header and sample
payload; a USB buffer usually contains several messages.

| Matched firmware / FPGA | High-Speed message | Super/SuperPlus message |
|---|---:|---:|
| firmware ≥ 2.5, FPGA ≥ 0.16 | 4,096 bytes | 8,192 bytes |
| firmware < 2.5, FPGA < 0.16 | 1,024 bytes | 2,048 bytes |

Mixed generations are rejected for timestamp streaming. `MetadataPacket` uses
the packet header's 32-bit-word payload count and exposes transport padding
separately. `MetadataHeader::to_bytes()` serializes fields portably.

### WebUSB

The crate compiles for `wasm32-unknown-unknown`. nusb's WebUSB backend needs
web-sys unstable APIs, so consumers must add to their `.cargo/config.toml`:

```toml
[target.wasm32-unknown-unknown]
rustflags = ["--cfg=web_sys_unstable_apis"]
```

Obtain a device with `nusb::request_device` (from a user gesture) or
`nusb::list_devices`, then open it with `BladeRf1::from_device(device).await`.
There is no `.wait()` on wasm, `Drop` performs no I/O, and transfers cannot be
cancelled, so always `close()` streams and the device explicitly.
RX teardown must keep its data source available until existing transfers finish.
For firmware loopback, send enough TX data; for triggered RX, release the trigger.
`Error::StreamDrainIncomplete { pending }` retains the stream for retry after a
five-second completion deadline. `pending_transfers()` reports uncollected
transfers. Dropping a stream does not prove that browser requests have stopped.

### Android and calibration storage

Open with `BladeRf1::from_fd(OwnedFd)` or `from_device`; Android has no enumeration
constructors. Duplicate the Java connection's FD before transferring ownership.
Choose an application directory explicitly with `load_dc_cal_tables_from_dir`
(requires the `serde` feature). For WebUSB, deserialize validated `DcCalTable`
values and install them with `set_dc_cal_table`; filesystem helpers require an
available native filesystem and the `serde` feature.

## BladeRF2 (early development)

BladeRF2 support has taken its first steps behind the opt-in `bladerf2`
feature. The implementation follows the C libbladeRF closely and reuses the
BladeRF1 file layout and API shape (`BladeRf2`, `RfLinkSession`,
`FlashSession`). So far it covers **device identification** only:

- discovery and open by USB VID/PID (`0x2CF0:0x5250`) or serial number
- FX3 firmware version and the minimum-firmware check (>= 2.0.0)
- SPI flash JEDEC ID and size, with libbladeRF's fallback when the chip is unknown
- calibration region: FPGA size (xA4/xA5/xA9) and VCTCXO trim
- FPGA status, version and source

```rust
use libbladerf_rs::MaybeFuture;
use libbladerf_rs::bladerf2::BladeRf2;

let mut dev = BladeRf2::from_first().wait()?;
let fpga_size = dev.flash_session().wait()?.read_flash_fpga_size().wait()?;
let mut rf = dev.rf_link_session().wait()?;
println!("{fpga_size:?}, FPGA v{}", rf.fpga_version().wait()?);
```

RF control (AD9361), streaming, FPGA loading and flashing are not implemented
yet. `bladerf2` is independent of `bladerf1`: either can be enabled alone, or
both together (`--no-default-features --features bladerf2` builds a
BladeRF2-only driver).

## Resources

The `resources/` directory holds the reference material used to develop the drivers. The PDFs are the source of truth. If the Markdown differs from the PDF, follow the PDF and fix the Markdown.

### How Markdown was created (and how to create more)

The [docling](https://github.com/docling-project/docling) converting tool was used.

1. Install it in a virtual environment:

   ```bash
   python3 -m venv ~/.venvs/docling
   ~/.venvs/docling/bin/pip install docling
   ```

2. Convert the PDF (run from the repository root):

   ```bash
   ~/.venvs/docling/bin/docling \
     resources/bladerf2_hardware_datasheets/original/ad9361/reference-manual-ug-570.pdf \
     --to md \
     --image-export-mode embedded \
     --no-ocr \
     --output resources/bladerf2_hardware_datasheets/markdown/ad9361
   ```

   `--output` is a directory. The result keeps the PDF's file name, so rename it if needed (here to `ug-570.md`).

3. The output was manually proofread against the original by contributors. Please check register maps, tables, bit fields, formulas and figures with particular care.

## Examples

Git-tracked examples live in `examples/bladerf1/` and `examples/bladerf2/`
(build and run from the repository root by package name):

| Package | Purpose |
|---------|---------|
| `info` | Basic device info and FPGA version |
| `info-bladerf2` | BladeRF2 identification: versions, FPGA size/source, flash, calibration |
| `rx-tx` | Plain SC16 RX and a TX helper with explicit lifecycle |
| `rx-async` | RX streaming with the awaited API on tokio (`--features tokio`) |
| `calibrate` | DC calibration on LMS6002D |
| `dc-cal-table` | DC calibration table management |
| `flash-firmware` | FX3 firmware flashing |
| `flash-fpga` | FPGA bitstream flashing |

```bash
cargo run -p info
cargo run -p rx-tx
cargo run -p rx-async
cargo run -p info-bladerf2
```

## Supported features

- **RF control**: frequency (host/FPGA tuning, quick-tune), gain (per-stage apportioning,
  gain modes, gain stage control), sample rate (integer and rational), bandwidth, LPF mode,
  RF port selection
- **Streaming**: zero-copy buffers (RX/TX), SC16 and timestamped SC16, version-gated
  `PacketMeta`, and pure packed-SC16 conversion helpers. Stock FPGA streaming
  rejects SC8 and packed SC16.
- **DC calibration**: on-demand LMS6002D calibration and frequency-specific
  apply. The validated host JSON tables, including filesystem auto-load, require
  the opt-in `serde` feature; without it, tables can still be built and installed
  in memory via `DcCalTable::new`/`set_dc_cal_table`
- **Flash**: erase/write/verify, calibration region (DAC trim, FPGA size)
- **FPGA**: host-based loading, flash autoload, source query, firmware log reading
- **Expansion boards**: XB-100 (GPIO/LED), XB-200 (filter bank, upconverter, auto filter),
  XB-300 (amplifier, TRX, output power)
- **Other**: SMB clock, VCTCXO tamer, triggers, loopback (LMS + FPGA), corrections (DC/phase),
  RX mux, retune scheduling, timestamps, firmware flashing

## Not supported (vs C libbladeRF)

- **BladeRF2** — device identification only; RF control, streaming and flashing not yet implemented
- **Synchronous API** — `bladerf_sync_config/rx/tx` not implemented
- **Bootloader** — jump to bootloader, load firmware from bootloader
- **OTP (one-time programmable)** — read/write/lock
- **Image helpers** — flash image allocate/free/read/write
- **Byte-level flash** — byte-addressed erase/read/write (page/sector only)
- **Wishbone** — master read/write
- **USB reset on open** — configuration option
- **Multi-device / MIMO** — clock sync helpers
- **Tuning mode get** — missing getter
- **Gain calibration tables** — bladeRF2-specific (not applicable to BladeRF1; not yet ported for BladeRF2)

## Developers

Contributions are welcome. The architecture is documented in [`AGENTS.md`](AGENTS.md).
The release and maintenance workflow is documented in [`MAINTAINERS.md`](MAINTAINERS.md).

### Commit messages

Commits must follow [Conventional Commits](https://www.conventionalcommits.org/).
A husky-rs `commit-msg` hook (`.husky/commit-msg`) validates each message with
[`git-cliff`](https://git-cliff.org) (`cargo install git-cliff`). The hook
installs automatically on `cargo build` / `cargo test`; set `NO_HUSKY_HOOKS=1`
to skip installation.

For debugging, compare USB traffic between [libbladeRF] and [libbladerf-rs] using
[Wireshark](https://www.wireshark.org/download.html):

```bash
sudo usermod -a -G wireshark <your_user>
sudo modprobe usbmon
sudo setfacl -m u:<your_user>:r /dev/usbmon*
```

Filter example:

```wireshark
usb.bus_id == 1 and usb.device_address == 2
```

### Datasheets

- [SI5338 Datasheet](https://www.skyworksinc.com/-/media/Skyworks/SL/documents/public/data-sheets/Si5338.pdf)
- [SI5338 Reference Manual](https://www.skyworksinc.com/-/media/Skyworks/SL/documents/public/reference-manuals/Si5338-RM.pdf)
- [LMS6002D Datasheet](https://cdn.sanity.io/files/yv2p7ubm/production/47449c61cd388c058561bfd3121b8a10b3d2c987.pdf)
- [LMS6002D Programming and Calibration Guide](https://cdn.sanity.io/files/yv2p7ubm/production/d20182c51057add570a74bd51d9c1336e814ea90.pdf)
- [DAC161S055 Datasheet](https://www.ti.com/lit/ds/symlink/dac161s055.pdf)

## Documentation

```bash
cargo doc --features bladerf1 --no-deps --lib --bins --examples
```

## Testing

### Unit tests (no hardware)

```bash
cargo test --lib
cargo test --test unit
```

### Integration tests (requires BladeRF1)

```bash
cargo test --features bladerf1 --tests -- --test-threads=1
```

### Integration tests (requires BladeRF2)

```bash
cargo test --features bladerf2 --test bladerf2 -- --test-threads=1
```

### Specific test

```bash
cargo test --features bladerf1 --test bladerf1 -- frequency -- --test-threads=1
```
