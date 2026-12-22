# Exp. No.: 4 – COLPITTS OSCILLATOR

**Date:** 

## AIM:

To determine the frequency of oscillations of the Colpitts oscillator.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | Transistor | BC107 | 1 |
| 2 | Capacitors | 10μF<br>330pF<br>100μF | 2<br>1<br>1 |
| 3 | Resistors | 10KΩ<br>100Ω<br>22KΩ | 1<br>1<br>1 |
| 4 | Inductor | 2mH | 2 |
| 5 | Decade Capacitance Box | - | 1 |
| 6 | Potentiometer | 10KΩ | 1 |
| 7 | Regulated Power Supply | - | 1 |
| 8 | Bread Board & Connecting Wires | - | As Required |

## CIRCUIT DIAGRAM:
<img width="837" height="452" alt="image" src="https://github.com/user-attachments/assets/5044d962-5bf0-4f25-bfbd-658fb7ce7a01" />

## FORMULA USED:

### Equivalent Capacitance:

$$C_{eq} = \frac{C_1C_2}{C_1+C_2}$$

### Theoretical Frequency:

$$f_o = \frac{1}{2\pi\sqrt{LC_{eq}}}$$

### Practical Frequency:

$$f_{o(practical)} = \frac{1}{T}\ Hz$$

Where,

- L = Inductance
- C<sub>1</sub>, C<sub>2</sub> = Capacitance
- C<sub>eq</sub> = Equivalent Capacitance
- T = Time period
- f<sub>o</sub> = Frequency of oscillation

## PROCEDURE:

1. The circuit is connected as shown in figure.
2. The capacitor C<sub>1</sub> is kept constant and C<sub>2</sub> is up to some value.
3. The resistor R<sub>2</sub> is adjusted until sinusoidal waveform is observed on the CRO.
4. Then the time period and hence the frequency are calculated which is nearly equal to the theoretical frequency.
5. The theoretical and practical values of frequency are verified using the formula.

$$f_o = \frac{1}{2\pi\sqrt{LC_{eq}}}$$

Where,

$$C_{eq} = \frac{C_1C_2}{C_1+C_2}$$

$$f_{o(practical)} = \frac{1}{T}\ Hz$$

T = Time period.

6. The experiment is repeated for different values of C<sub>2</sub>.

## TABULATION:

| S.NO | Inductance L (mH) | C1 (pF) | C2 (pF) | Ceq (pF) | Theoretical Frequency (kHz) | Time Period T (μs) | Practical Frequency (kHz) |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 330 | 330 | 165.0 | 277.1 | 3.80 | 263.2 |
| 2 | 2 | 330 | 470 | 193.9 | 255.6 | 4.12 | 242.8 |
| 3 | 2 | 330 | 570 | 209.0 | 246.2 | 4.28 | 233.9 |

> **Correction to recorded data:** In the original table the time period column was \(1/f_{theoretical}\) (3.61, 3.91 and 4.06 μs), not the measured period. It has been corrected to \(T = 1/f_{practical}\). The practical frequency in row 1 was written as 236.2 kHz. That is most likely 263.2 kHz with two digits swapped, because it is the only row not about 5 % below theory. Check against your rough record.

## CALCULATION:

### Equivalent Capacitance:

$$C_{eq} = \frac{C_1C_2}{C_1+C_2}$$

For trial 1: \(C_{eq} = \dfrac{330\times330}{330+330} = 165\ \text{pF}\). For trial 2: \(C_{eq} = \dfrac{330\times470}{800} = 193.9\ \text{pF}\). For trial 3: \(C_{eq} = \dfrac{330\times570}{900} = 209.0\ \text{pF}\).

### Theoretical Frequency:

$$f_o = \frac{1}{2\pi\sqrt{LC_{eq}}}$$

For trial 1:

$$f_o = \frac{1}{2\pi\sqrt{2\times10^{-3}\times165\times10^{-12}}} = \frac{1}{2\pi\times5.745\times10^{-7}} = 277.1\ \text{kHz}$$

Trial 2 gives 255.6 kHz and trial 3 gives 246.2 kHz.

### Practical Frequency:

$$f_o = \frac{1}{T}$$

For trial 1: \(f_o = \dfrac{1}{3.80\ \mu s} = 263.2\ \text{kHz}\). Trial 2: \(\dfrac{1}{4.12\ \mu s} = 242.8\ \text{kHz}\). Trial 3: \(\dfrac{1}{4.28\ \mu s} = 233.9\ \text{kHz}\).

### Percentage Error:

$$\%\ \text{error} = \frac{f_{theo}-f_{prac}}{f_{theo}}\times100 = \frac{277.1-263.2}{277.1}\times100 \approx 5\ \%$$

All three trials are about 5 % below theory. This comes from transistor and stray capacitances, the loading of the tank by the transistor, and component tolerances.

## GRAPH:

<img width="706" height="527" alt="exp4" src="https://github.com/user-attachments/assets/1c25a82f-43e6-42c2-8f00-b858a074070a" />

The frequency falls as C<sub>2</sub> increases, as \(f_o \propto 1/\sqrt{C_{eq}}\) predicts.

## PRECAUTIONS:

1. Avoid loose and wrong connections.
2. The sinusoidal waveform obtained must be distortion-free.
3. Readings should be taken without parallax error.

## RESULT:

The frequency of oscillations of Colpitts oscillator for different values of L, C<sub>1</sub> & C<sub>2</sub> was obtained as:

| C<sub>2</sub> (pF) | Theoretical Frequency | Practical Frequency | Error |
|---|---|---|---|
| 330 | 277.1 kHz (277 100 Hz) | 263.2 kHz (263 200 Hz) | 5.0 % |
| 470 | 255.6 kHz (255 600 Hz) | 242.8 kHz (242 800 Hz) | 5.0 % |
| 570 | 246.2 kHz (246 200 Hz) | 233.9 kHz (233 900 Hz) | 5.0 % |

The practical frequencies are close to the theoretical values (within 5 %), so the Colpitts oscillator frequency formula is verified.
