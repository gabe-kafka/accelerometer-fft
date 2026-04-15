# accelerometer-fft — Product Requirements

## Purpose

Run an onboard FFT on the Thingy:91 X to extract dominant vibration frequencies from live accelerometer data, send only the extracted peaks over LTE-M / BLE, and keep the device on battery indefinitely. The goal is to replace raw-waveform streaming with on-device spectral analysis for structural and mechanical vibration monitoring.

## Why onboard FFT

Streaming raw 3-axis acceleration at a useful sample rate (~400 Hz) costs ~4.8 kB/s sustained, or roughly 400 kB/day per device. Over LTE-M that is both expensive and power-hungry, and it forces the backend to do spectral work on data that is almost entirely noise between a handful of modal peaks.

Running the FFT on the nRF5340 and sending only the top-K (frequency, amplitude) pairs per window reduces the uplink payload by roughly three orders of magnitude, keeps the raw data private, and turns the device into a spectral sensor rather than a waveform logger. Battery life flips from "hours" to "months" for typical measurement cadences.

## Hardware context

Target platform is the Nordic Semiconductor **Thingy:91 X**:

- **Application MCU**: nRF5340 — dual-core Arm Cortex-M33 @ 128 MHz, FPU, DSP extensions. The application core runs the FFT.
- **Cellular modem**: nRF9151 — LTE-M / NB-IoT uplink.
- **Accelerometer**: ADXL367 — 3-axis, ultra-low-power MEMS, configurable output data rate (ODR) from 12.5 Hz to ~3200 Hz, 512-sample FIFO, programmable anti-alias filter.
- **RAM**: 512 kB on the nRF5340 app core — plenty of headroom for multi-kB FFT buffers.

Software stack is Zephyr RTOS via Nordic Connect SDK (NCS), with CMSIS-DSP used for the FFT primitives.

## Signal chain

1. **Configure the ADXL367 at ODR = 400 Hz** as the default. This gives a Nyquist frequency of 200 Hz, which covers nearly all structural and low-rotational-speed mechanical vibration content. The ODR is configurable for use cases that need higher bandwidth.
2. **Set the ADXL367 anti-alias low-pass filter corner** below Nyquist (e.g. ODR/4 = 100 Hz) to prevent out-of-band energy from folding back into the spectrum.
3. **Buffer N samples into the ADXL367 FIFO** and drain into an MCU-side ring buffer. Default N = 1024, which gives a 2.56 s acquisition window and a frequency resolution of `Δf = fs / N = 0.39 Hz`. FFT size is configurable at compile time or runtime.
4. **Apply a window function** (Hann by default, Hamming as an alternative) to the captured samples to reduce spectral leakage. This is not optional — peaks on unwindowed data smear badly, especially when the true frequency falls between FFT bins.
5. **Run the FFT** via `arm_rfft_fast_f32` from CMSIS-DSP. Per-axis FFT, so three independent spectra (X, Y, Z) per measurement window.
6. **Compute the magnitude spectrum** via `arm_cmplx_mag_f32`.
7. **Pick the top-K peaks** from each axis's magnitude spectrum. K is configurable (default K = 5). Peaks are picked with a minimum-separation constraint to avoid reporting the same mode twice from adjacent bins.
8. **Transmit** the (frequency, amplitude, axis) tuples via LTE-M to the backend (or BLE to a paired gateway in gateway-connected deployments). Raw samples are not transmitted in the default mode.

## Frequency resolution and trade-offs

| Parameter | Default | Rationale |
|---|---|---|
| Sample rate (ODR) | 400 Hz | Covers 0–200 Hz — sufficient for buildings, bridges, most rotating machinery |
| FFT size (N) | 1024 | Δf ≈ 0.39 Hz, window ≈ 2.56 s, ~16 kB RAM for f32 buffers |
| Window | Hann | Good peak localization, modest scalloping loss |
| Top-K peaks | 5 per axis | ~60 bytes of uplink payload per measurement window |

The defaults target buildings and rotating machinery with modal frequencies roughly in the 1–100 Hz range. Slower structures (long-period towers with modes below 1 Hz) benefit from larger N (2048 or 4096) and slightly lower ODR; faster rotating machinery benefits from higher ODR.

## Power strategy

The FFT is compute-heavy but only runs during the active window. The device operates in a **batch-and-sleep** pattern:

1. Wake on a timer at the configured measurement cadence (default: every 5 minutes).
2. Turn the ADXL367 on and let the FIFO fill for one FFT window (~2.56 s at default settings).
3. Drain the FIFO, run the FFT pipeline, compute peaks.
4. Turn the ADXL367 off.
5. Establish the LTE-M connection, send the peak payload, tear down.
6. Sleep until the next wake.

Continuous spectral monitoring (back-to-back FFT windows with no sleep) is supported as an optional mode for use cases like impact-driven modal surveys, but is not the default.

## Success criteria (v1)

- Onboard FFT pipeline runs end-to-end on the Thingy:91 X with the default configuration.
- Known-frequency bench test (mechanical shaker or turntable at a calibrated frequency) recovers the correct peak within ±1 bin (±0.39 Hz at defaults) on all three axes.
- Measurement cadence of once every 5 minutes sustains ≥ 30 days on the Thingy:91 X internal battery without charging, with LTE-M uplink.
- Uplink payload per measurement window is ≤ 256 bytes for 3 axes × 5 peaks including metadata.
- Noise floor on a stationary device is flat within one order of magnitude across the band, with no obvious aliasing artifacts near `ODR/2`.

## Out of scope (v1)

- No time-domain logging or raw waveform uplink in the default mode.
- No time synchronization or multi-device phase coherence — each device reports its own spectrum independently. Phase-coherent multi-sensor modal analysis is a separate project.
- No on-device modal analysis beyond peak picking (no mode shape, no damping extraction, no frequency tracking over time). The backend can compute those from time series of peaks.
- No Edge Impulse / TFLite model integration for classification. Spectral output is raw peaks, not classified events.
- No OTA configuration of FFT parameters in v1 — defaults are compile-time; runtime reconfiguration via a downlink command is a v2 feature.
- No support for the original Thingy:91 (nRF9160 + ADXL372 high-g). Hardware target is the Thingy:91 X specifically.

## Open questions

- Windowing choice: Hann vs. Hamming vs. Blackman-Harris. Hann is the default based on general-purpose guidance, but specific deployment types (e.g. impact testing) may favor a flatter window.
- Peak-picking thresholds: absolute vs. relative (top-K vs. peaks above `noise_floor × N`). The default is top-K, but relative picking may be more useful once noise floors are characterized.
- Payload format: CBOR vs. protobuf vs. raw-packed bytes. Defer until backend ingest is defined.
- Per-axis FFT vs. magnitude-of-vector FFT: per-axis preserves directional information but triples the compute. Default is per-axis; revisit if power budget is tight.

## Related work

- `accelerometer-easy` — firmware and hardware scaffold for the base Thingy:91 X platform this project builds on.
- Nordic Connect SDK machine-health-monitoring sample applications — reference for the ADXL367 + CMSIS-DSP + Zephyr integration path.
