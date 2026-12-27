# Cardio_Chip

Cardio_Chip is a mixed-signal ASIC project for detecting ECG R-peaks and measuring the time between heartbeats. The planned chip will output a pulse for each detected beat, RR intervals, heart rate in BPM and heart rate variability metrics.

**Current status** — The analog front end is simulated in LTspice. A saved run produced 15.50 mV peak from a 1 mV peak differential input at 10 Hz. The custom 16-bit ADC and digital signal processing (DSP) hardware are in the design stage.

## Signal path

```text
Differential ECG input
        ↓
Instrumentation amplifier (4×)
        ↓
High-pass (0.482 Hz) → Low-pass (39.8 Hz, 4×)
        ↓
ADC bias and gain adjustment
        ↓
16-bit SAR ADC → Sampled ECG waveform
        ↓
QRS detection → R-peak timestamps → RR intervals → BPM and HRV
```

The analog prototype uses generic op-amps on ±15 V rails. Its nominal gain is 16 V/V. The ADC input range and bias, gain distribution and anti-aliasing requirements still need verification before integration.

## Run the analog simulation

1. Open [analog/AFE.asc](analog/AFE.asc) in LTspice and run the existing 3-second transient analysis.
2. Plot `V(VinN,VinP)`, `V(INA_Out)`, `V(HPF_Out)` and `V(Vout)`. Both inputs share a 1 V bias and 100 mV peak of 60 Hz interference.
3. Inspect the final second to exclude startup. Compare half the peak-to-peak swing with the saved results below.

| Signal | Peak amplitude at 10 Hz |
| --- | ---: |
| Differential input | 1.000 mV |
| Instrumentation amplifier output | 4.000 mV |
| High-pass output | 3.996 mV |
| Low-pass output | 15.500 mV |

These values come from an earlier run. The [analog front-end report](ANALOG_FRONT_END.md) derives the transfer function and lists the remaining checks.

## Digital processing plan

The first implementation will use a Pan–Tompkins-inspired detector. At the proposed **500 samples/s**, each sample represents 2 ms.

1. Convert the 16-bit ADC output to signed samples according to its coding format.
2. Use a five-point FIR differentiator to emphasize steep slopes, then square the result.
3. Sum the last 75 squared samples to estimate signal energy over 150 ms.
4. Apply adaptive thresholds and a refractory period to identify candidate beats.
5. Locate the R-peak in the buffered ECG near each candidate. Use its sample index for timing so processing delay does not shift the reported beat location.

At 500 samples/s, two peaks separated by 400 samples give an RR interval of 800 ms and a heart rate of 75 BPM.

**Next milestone** — Implement the differentiator in a reference model and verify its fixed-point Verilog output sample by sample. Compare detection with and without a 5–15 Hz digital band-pass filter on annotated ECG recordings before committing to the extra hardware.

## Project files

- [ASIC design brief](ECG_ASIC_DESIGN_BRIEF.md) — system scope and design decisions
- [Instrumentation amplifier](analog/ina.asc) and [active filter](analog/AF.asc) — standalone LTspice circuits
- [Integrated front end](analog/AFE.asc) — transient test circuit
- [Simulation screenshots](screenshots_analog/) — earlier LTspice plots

This is a simulation and hardware design project. Patient safety and clinical performance have not been evaluated.
