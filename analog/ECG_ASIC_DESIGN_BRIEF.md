# ECG Processing ASIC Design Brief

## Project scope

The project is an ECG signal-processing ASIC. The current repository contains LTspice work for an analog front end, specifically an instrumentation-amplifier prototype and an active band-pass filter. Verilog processing and the ADC interface are future parts of the system.

The current schematics are topology studies. They use generic LTspice op-amp models with ±15 V supplies and do not yet define a CMOS process, transistor-level amplifier, ADC, or physical-design flow.

## Current repository findings

### Active band-pass filter

`AF.asc` contains a first-order inverting high-pass stage followed by a first-order inverting low-pass stage.

- High-pass input network: C2 = 1 µF in series with R3 = 330 kΩ, with R4 = 330 kΩ feedback.
- High-pass corner: approximately 0.482 Hz.
- High-pass gain above its corner: approximately −1.
- Low-pass feedback network: R2 = 40 kΩ in parallel with C1 = 100 nF, with R1 = 10 kΩ as the input resistor.
- Low-pass corner: approximately 39.8 Hz.
- Low-pass passband gain: approximately −4.
- Combined midband gain: approximately +4.
- Combined response peak: approximately 4.38 Hz.

The 40 kΩ resistor is part of the low-pass feedback time constant. R1 sets the stage gain. The saved transient stimulus combines 0.05 Hz, 10 Hz, and 500 Hz tones and has a much larger amplitude than an ECG input, so it demonstrates basic filtering rather than realistic input performance.

### Instrumentation amplifier

`ina.asc` contains a three-op-amp instrumentation-amplifier topology. Its resistor ratios imply an idealized nominal differential gain near 647. The current source values apply a 1 mV differential DC input. The saved log only confirms that LTspice found an operating point. Gain accuracy, common-mode rejection, bandwidth, input range, noise, offset behavior, and output headroom have not yet been demonstrated.

## Proposed signal path

```text
Electrodes
   ↓
Input protection and biasing
   ↓
Instrumentation amplifier with staged gain
   ↓
Analog band-pass and anti-alias filtering
   ↓
ADC
   ↓
Verilog sample interface and digital processing
   ↓
ECG samples, R-peak events, heart-rate/status outputs
```

The final outputs depend on the project requirements. R-peak detection and heart-rate calculation are candidate functions, not confirmed requirements.

## Design decisions to lock down

1. Intended ECG bandwidth and use case.
2. Number of channels or leads.
3. Expected differential signal amplitude, electrode offset, common-mode range, and interference levels.
4. ASIC supply voltage and analog input/output common-mode levels.
5. ADC location, input range, resolution, sample rate, and interface timing.
6. Required digital outputs and acceptable detection latency.
7. Target CMOS process, available device models, and design flow.

## Recommended implementation sequence

### 1. Turn the schematics into measurable specifications

Run AC analysis for the complete filter and record gain and phase at the intended passband edges, 50/60 Hz, and frequencies above Nyquist. Run transient analysis using ECG-sized differential waveforms, electrode offsets, baseline drift, mains interference, and motion artifacts. Record clipping and recovery behavior.

For the instrumentation amplifier, sweep differential input and common-mode input separately. Measure closed-loop gain, common-mode rejection, bandwidth, input-referred noise, output swing, and sensitivity to resistor mismatch. Revisit the approximately 647 gain after checking the expected electrode offset and ADC headroom.

### 2. Define the analog-to-digital boundary

Specify the ADC input range, bias point, allowed source impedance, anti-alias response, sample rate, resolution, coding format, and clock relationship. Use this contract to distribute gain across the amplifier and filter stages.

### 3. Replace idealized analog assumptions with the chosen ASIC process

Once a process and device models are selected, design transistor-level amplifier stages and any on-chip filter elements. Recheck noise, mismatch, process/voltage/temperature variation, stability, power, and area. External capacitors may be appropriate if the required on-chip capacitance is too large.

### 4. Develop the Verilog datapath

Start with ADC sample capture, sign extension/scaling, reset behavior, and a documented fixed-point format. Add digital filtering only where the analog response and noise budget support it. Add QRS/R-peak detection and heart-rate logic if those are confirmed system requirements.

### 5. Verify and implement the ASIC

Create testbenches using representative ECG data and defined corner cases. Compare digital results to a reference model. Then synthesize against the target library, review timing, area, and power, and continue through physical design and signoff.

## Immediate milestone

Establish a one-page system specification for the ECG bandwidth, input signal/offset range, supply, ADC range/resolution/sample rate, channel count, and required outputs. These values determine whether the present gain and filter corners fit the intended ASIC.

## Evidence limits

This brief is based on the checked-in LTspice schematics, logs, transient text output, and screenshots. The analog cutoff values above are first-order estimates from the component topology. The filter's exact full-circuit response and the instrumentation amplifier's practical performance still need dedicated simulation. No medical performance or patient-safety claim is established by the current files.
