# Exp. No.: 5 – HARTLEY OSCILLATOR

**Date:** 

## AIM:

To determine the frequency of oscillations of Hartley oscillator.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | Transistor | BC107 | 1 |
| 2 | Potentiometer | 10KΩ | 1 |
| 3 | Resistors | 10KΩ<br>22KΩ<br>100Ω | 1<br>1<br>1 |
| 4 | Capacitors | 10μF<br>100μF<br>470pF | 2<br>1<br>1 |
| 5 | Decade Inductance Box | - | 2 |
| 6 | TRPS | - | 1 |
| 7 | Bread Board & Connecting Wires | - | As Required |
| 8 | CRO with probes | - | 1 |

## CIRCUIT DIAGRAM:
<img width="810" height="365" alt="image" src="https://github.com/user-attachments/assets/cc564f4f-b74e-494a-aa18-8bd50a1f7d97" />


## FORMULA USED:

### Equivalent Inductance:

$$L_{eq} = L_1 + L_2$$

### Theoretical Frequency:

$$f_o = \frac{1}{2\pi\sqrt{L_{eq}C}}$$

### Practical Frequency:

$$f_{o(practical)} = \frac{1}{T}\ Hz$$

Where,

- L<sub>1</sub>, L<sub>2</sub> = Inductance
- L<sub>eq</sub> = Equivalent Inductance
- C = Capacitance
- T = Time period
- f<sub>o</sub> = Frequency of oscillation

## PROCEDURE:

1. Connections are made as shown in circuit diagram.
2. The inductor L<sub>2</sub> is up to some value, keeping inductor L<sub>1</sub> constant.
3. The potentiometer R<sub>2</sub> is adjusted until sinusoidal waveform is observed on CRO.
4. The time period and hence the frequency are calculated for the wave obtained which is nearly equal to the theoretical frequency.
5. The experiment is repeated for different values of L<sub>2</sub> and each time the time period is noted.

## TABULATION:

| S.NO | Capacitance C (pF) | L1 (mH) | L2 (mH) | Leq (mH) | Theoretical Frequency (kHz) | Time Period T (μs) | Practical Frequency (kHz) |
|---|---|---|---|---|---|---|---|
| 1 | 470 | 3 | 3 | 6 | 94.8 | 11.11 | 90.0 |
| 2 | 470 | 3 | 4 | 7 | 87.7 | 11.99 | 83.4 |
| 3 | 470 | 3 | 5 | 8 | 82.1 | 12.82 | 78.0 |

> **Correction to recorded data:** In the original table the time period column was \(1/f_{theoretical}\) (10.55, 11.40 and 12.18 μs), not the measured period. It has been corrected to \(T = 1/f_{practical}\).

## CALCULATION:

### Equivalent Inductance:

$$L_{eq} = L_1 + L_2$$

For trial 1: \(L_{eq} = 3 + 3 = 6\ \text{mH}\). Trial 2: \(3 + 4 = 7\ \text{mH}\). Trial 3: \(3 + 5 = 8\ \text{mH}\). Mutual inductance is neglected because separate decade inductance boxes are used.

### Theoretical Frequency:

$$f_o = \frac{1}{2\pi\sqrt{L_{eq}C}}$$

For trial 1:

$$f_o = \frac{1}{2\pi\sqrt{6\times10^{-3}\times470\times10^{-12}}} = \frac{1}{2\pi\times1.679\times10^{-6}} = 94.8\ \text{kHz}$$

Trial 2 gives 87.7 kHz and trial 3 gives 82.1 kHz.

### Practical Frequency:

$$f_o = \frac{1}{T}$$

For trial 1: \(f_o = \dfrac{1}{11.11\ \mu s} = 90.0\ \text{kHz}\). Trial 2: \(\dfrac{1}{11.99\ \mu s} = 83.4\ \text{kHz}\). Trial 3: \(\dfrac{1}{12.82\ \mu s} = 78.0\ \text{kHz}\).

### Percentage Error:

$$\%\ \text{error} = \frac{f_{theo}-f_{prac}}{f_{theo}}\times100 = \frac{94.8-90.0}{94.8}\times100 \approx 5\ \%$$

## GRAPH:

<img width="702" height="532" alt="exp5" src="https://github.com/user-attachments/assets/689d75ae-e011-4c07-a49e-1633c05425b2" />

The frequency falls as L<sub>2</sub> increases, as \(f_o \propto 1/\sqrt{L_{eq}}\) predicts.

## PRECAUTIONS:

1. Avoid loose contacts.
2. Avoid wrong connections.

## RESULT:

The frequency of oscillations of Hartley oscillator for different values of C, L<sub>1</sub> & L<sub>2</sub> was obtained as:

| L<sub>2</sub> (mH) | Theoretical Frequency | Practical Frequency | Error |
|---|---|---|---|
| 3 | 94.8 kHz (94 800 Hz) | 90.0 kHz (90 000 Hz) | 5.0 % |
| 4 | 87.7 kHz (87 700 Hz) | 83.4 kHz (83 400 Hz) | 4.9 % |
| 5 | 82.1 kHz (82 100 Hz) | 78.0 kHz (78 000 Hz) | 5.0 % |

The practical frequencies are close to the theoretical values (within 5 %), so the Hartley oscillator frequency formula is verified.
