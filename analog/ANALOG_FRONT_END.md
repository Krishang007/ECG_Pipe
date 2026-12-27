# Analog Front End

## Progress to date

I built the ECG front end in LTspice in three steps. The integrated circuit produces **15.50 mV peak for a 1 mV peak differential input at 10 Hz** in the saved transient simulation. That agrees with the calculated gain at this frequency.

1. I built a [three-op-amp instrumentation amplifier](analog/ina.asc) with a gain of 4 V/V. Keeping the first-stage gain low limits the voltage swing caused by electrode DC offsets.
2. I built a [standalone active band-pass filter](analog/AF.asc) and used a three-tone input to exercise the response below the passband (0.05 Hz), inside it (10 Hz) and above it (500 Hz). This test used 1 V peak per tone.
3. I connected both circuits in [AFE.asc](analog/AFE.asc) and changed the stimulus to a millivolt-scale differential signal with common-mode interference. The prototype uses generic op-amps on ±15 V rails.

```text
VinP, VinN → INA → INA_Out → high-pass → HPF_Out → low-pass → Vout
```

### Integrated transient test

Both inputs share a 1 V DC bias and a 100 mV peak, 60 Hz sine wave. The 10 Hz contributions are equal and opposite, each with a peak amplitude of 0.5 mV. Subtracting VinP from VinN gives a 1 mV peak sine wave at 10 Hz.

To reproduce the test, run `AFE.asc` for 3 s with a maximum time step of 50 µs. Plot `V(VinN,VinP)` and the three nodes below. Measure half the peak-to-peak voltage over 2–3 s to exclude startup.

| Node | Calculated peak at 10 Hz | Saved simulation peak |
| --- | ---: | ---: |
| `INA_Out` | 4.000 mV | 4.000 mV |
| `HPF_Out` | 3.995 mV | 3.996 mV |
| `Vout` | 15.499 mV | 15.500 mV |

The saved local `AFE.raw` predates the latest schematic save. The table records that earlier run. The two filter stages account for the difference between the nominal gain of 16 V/V and the observed 15.50 V/V at 10 Hz. A separate common-mode test is needed to quantify 60 Hz rejection.

### Remaining verification before ADC integration

- Repeat the transient run on the current schematic. Sweep differential AC gain and phase across both corners, 50/60 Hz and the proposed ADC sampling band.
- Sweep electrode offset and common-mode voltage independently. Check each amplifier output for clipping and measure recovery after an offset step. Repeat with resistor mismatch and realistic op-amp models.
- Set the ADC input range, bias and sample rate. At the proposed 500 samples/s, the existing low-pass stage attenuates 250 Hz by about 16 dB relative to its DC gain. Check interference that folds into the ECG band, including 460–499.5 Hz, before selecting the final filter order and post-filter gain.

## Instrumentation amplifier

The instrumentation amplifier (INA) presents a high input impedance to the electrodes, amplifies the weak differential ECG signal and rejects signals common to both inputs, including mains interference.

The INA is DC-coupled, so it also amplifies differential electrode offsets. For a design test of ±300 mV, even a gain of 4 V/V produces a ±1.2 V output shift. The design therefore uses the low end of the candidate 4–10 V/V range (12–20 dB) and applies the remaining gain after the high-pass stage removes DC.

### Three-op-amp transfer function

For matched input feedback resistors R1 = R4 and difference-stage pairs R2 = R5 and R3 = R6, the ideal output is

$$
V_{out}=G_{INA}(V_{in+}-V_{in-})+V_{ref}
$$

$$
G_{INA}=\left(1+\frac{R_1+R_4}{R_{Gain}}\right)\frac{R_3}{R_2}
$$

In the integrated schematic, the difference stage subtracts the VinP path from the VinN path. Use **VinN − VinP** for the positive differential input in this equation. The reference is ground.

With R2 = R3 = R5 = R6, the difference stage has unity gain and the expression simplifies to

$$
G_{INA}=1+\frac{2R_1}{R_{Gain}}
$$

### Component values and DC offset headroom

R1 and R4 are 15 kΩ each. RGain, R2, R3, R5 and R6 are 10 kΩ each. Using kΩ throughout gives

$$
G_{INA}=\left(1+\frac{15+15}{10}\right)\frac{10}{10}=4.00\ \mathrm{V/V}\quad(12.04\ \mathrm{dB})
$$

$$
\Delta V_{out,DC}=4.00(\pm 0.30\ \mathrm{V})=\pm 1.20\ \mathrm{V}
$$

The calculated shift fits comfortably within the simulated ±15 V rails. A proposed 3.3 V design biased at 1.65 V would require an INA output range of **0.45–2.85 V**. That leaves 0.45 V to either rail before signal swing. Actual headroom depends on the input common-mode range, internal node voltages and output swing of the selected amplifiers. A 1.8 V supply cannot accommodate that full shift at 4× gain.

The nominal combined gain is 4 × 4 = **16 V/V (24.08 dB)**.

### Practical matching

Match R1 and R4 for input-stage symmetry. Common-mode rejection depends strongly on matching the ratios R3/R2 and R6/R5. A 0.1% matched resistor network is a starting point for the prototype. Verify the resulting common-mode rejection ratio (CMRR) at 50 and 60 Hz. Using 10 kΩ for all four difference-stage resistors and RGain simplifies sourcing and balances resistor noise against amplifier loading.

## Active band-pass filter

The target band is approximately 0.5–40 Hz. The high-pass stage reduces baseline drift and the low-pass stage attenuates high-frequency interference. For an ideal inverting amplifier,

$$
H(s)=-\frac{Z_f(s)}{Z_{in}(s)}
$$

The equations below use the standalone filter labels. The integrated schematic renumbers the resistors.

| Function | AF.asc | AFE.asc | Value |
| --- | --- | --- | ---: |
| High-pass input | R3 | R9 | 330 kΩ |
| High-pass feedback | R4 | R10 | 330 kΩ |
| High-pass series capacitor | C2 | C2 | 1 µF |
| Low-pass input | R1 | R7 | 10 kΩ |
| Low-pass feedback | R2 | R8 | 40 kΩ |
| Low-pass feedback capacitor | C1 | C1 | 100 nF |

### High-pass stage

C2 is in series with R3. It blocks DC and its impedance falls as frequency increases. The gain approaches −R4/R3 = −1.

$$
H_{HP}(s)=-\frac{R_4}{R_3+1/(sC_2)}=-\frac{0.33s}{1+0.33s}
$$

$$
f_L=\frac{1}{2\pi R_3 C_2}=\frac{1}{2\pi(330000)(10^{-6})}\approx 0.482\ \mathrm{Hz}
$$

### Low-pass stage

C1 is in parallel with R2. Their combined feedback impedance falls with frequency. R2 and C1 set the time constant, while R2 and R1 set the low-frequency gain.

$$
H_{LP}(s)=-\frac{R_2/R_1}{1+sR_2C_1}=-\frac{4}{1+0.004s}
$$

$$
f_H=\frac{1}{2\pi R_2 C_1}=\frac{1}{2\pi(40000)(100\times10^{-9})}\approx39.8\ \mathrm{Hz}
$$

### Combined frequency response

The gains multiply and the two inversions cancel. With time constants in seconds, the filter alone has the transfer function

$$
H_{BP}(s)=H_{HP}(s)H_{LP}(s)=\frac{1.32s}{(1+0.33s)(1+0.004s)}
$$

The nominal midband gain is (−1)(−4) = 4 V/V (12.04 dB). Both stages contribute some attenuation throughout the passband, so the actual ideal peak is slightly lower.

$$
f_0=\sqrt{f_Lf_H}\approx4.38\ \mathrm{Hz}
$$

$$
\left|H_{BP}(j2\pi f_0)\right|\approx3.95\ \mathrm{V/V}\quad(11.94\ \mathrm{dB})
$$

The quoted corners belong to the individual stages. The combined band-pass filter is second order overall, with one pole controlling each slope. Gain rises by about 20 dB per decade below the lower corner and falls by 20 dB per decade above the upper corner. Only the low-pass pole contributes to the high-frequency roll-off used for anti-aliasing.

## Complete analog front-end transfer function

For the polarity in [AFE.asc](analog/AFE.asc), define $V_d = V_{\mathrm{inN}} - V_{\mathrm{inP}}$. Assume ideal op-amps, matched resistor ratios and a grounded reference. The two filter inversions cancel, so the complete differential gain is

$$
H_{\mathrm{AFE}}(s)
= \frac{V_{\mathrm{out}}(s)}{V_d(s)}
= H_{\mathrm{INA}}(s) H_{\mathrm{HP}}(s) H_{\mathrm{LP}}(s)
= 4\left(\frac{-0.33s}{1+0.33s}\right)
\left(\frac{-4}{1+0.004s}\right).
$$

Multiplying the stages and expanding the denominator gives

$$
\boxed{H_{\mathrm{AFE}}(s)=\frac{5.28s}{(1+0.33s)(1+0.004s)}
=\frac{5.28s}{0.00132s^2+0.334s+1}}.
$$

Dividing through by 0.00132 gives the normalized second-order form with rounded coefficients.

$$
H_{\mathrm{AFE}}(s)\approx\frac{4000s}{s^2+253.03s+757.58}
$$

### Poles, zero and gain

| Property | Ideal response |
| --- | ---: |
| Zero | $s=0$ |
| High-pass pole | $s=-3.0303$ rad/s (0.482 Hz) |
| Low-pass pole | $s=-250$ rad/s (39.79 Hz) |
| Peak frequency | 4.38 Hz |
| Nominal midband gain | 16 V/V (24.08 dB) |
| Peak gain | 15.81 V/V (23.98 dB) |

The zero at the origin blocks DC at the final output. Both poles lie in the left half-plane, so the ideal second-order system is stable.

### Magnitude and phase

For $s=j\omega$ with $\omega=2\pi f$ in rad/s and $f>0$, the magnitude is

$$
|H_{\mathrm{AFE}}(j\omega)|=
\frac{5.28\omega}{\sqrt{[1+(0.33\omega)^2][1+(0.004\omega)^2]}}.
$$

The phase relative to the differential input is

$$
\phi(\omega)=\frac{\pi}{2}-\arctan(0.33\omega)-\arctan(0.004\omega).
$$

### Check against the 10 Hz transient test

At 10 Hz, the calculated gain is $|H_{\mathrm{AFE}}(j2\pi\cdot10)|\approx15.4994$ V/V. A 1 mV peak differential input therefore produces **15.50 mV peak** at the output, matching the saved transient result to the displayed precision.
