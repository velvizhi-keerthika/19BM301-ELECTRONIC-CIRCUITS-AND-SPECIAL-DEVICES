# Exp. No.: 2 – VOLTAGE REGULATION USING ZENER DIODE

**Date:** 

## AIM:

To implement the Zener Diode as Voltage Regulator.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | RPS (Regulated Power Supply) | (0-30) V | 1 |
| 2 | Ammeter | (0-30) mA | 1 |
| 3 | Voltmeter | (0-10) V<br>(0-1) V | 1<br>1 |
| 4 | Connecting Wires | - | As Required |
| 5 | Bread Board | - | 1 |
| 6 | Resistors | 1KΩ | 1 |
| 7 | Zener Diode | FZ 5V6 / FZ 6V2 | 1 |

## THEORY:

Zener diodes have many of the same basic properties of ordinary semiconductor diodes. When forward biased, they conduct in the forward direction and have the same turn on voltage as ordinary diodes. For silicon this is about 0.6 volts.

In the reverse direction, the operation of a Zener diode is quite different to an ordinary diode. For low voltages the diodes do not conduct as would be expected. However, once a certain voltage is reached the diode "breaks down" and current flows. Looking at the curves for a Zener diode, it can be seen that the voltage is almost constant regardless of the current carried. This means that a Zener diode provides a stable and known reference voltage. Hence they are used as Voltage regulators.

## CIRCUIT DIAGRAM:
<img width="811" height="281" alt="image" src="https://github.com/user-attachments/assets/46464dc8-d681-43bc-a62e-227fe722c758" />


## PROCEDURE:

1. The connections are made as per the circuit diagram.
2. Keep Load resistance R<sub>L</sub> constant.
3. Vary the Input voltage and note down the corresponding output voltage.
4. Now keep voltage constant vary the R<sub>L</sub> and note down the voltmeter corresponding reading.
5. Plot the respective regulations graph.

## TABULATION:

### LINE REGULATION:

Load Resistance R<sub>L</sub> ≈ 0.8 KΩ (series resistor R<sub>S</sub> = 1 KΩ)

| S.NO | Input Voltage V<sub>in</sub> (V) | Output Voltage V<sub>out</sub> (V) |
|---|---|---|
| 1 | 4.5 | 2.0 |
| 2 | 7.0 | 3.0 |
| 3 | 7.5 | 3.2 |
| 4 | 9.0 | 3.9 |
| 5 | 11.3 | 4.6 |
| 6 | 13.2 | 5.2 |
| 7 | 15.0 | 5.2 |
| 8 | 17.4 | 5.2 |

### LOAD REGULATION:

Input Voltage V<sub>in</sub> ≈ 11 V (series resistor R<sub>S</sub> = 1 KΩ)

| S.NO | Load Resistance R<sub>L</sub> (Ω) | Output Voltage V<sub>out</sub> (V) |
|---|---|---|
| 1 | 0 | 0 |
| 2 | 100 | 1.0 |
| 3 | 200 | 1.8 |
| 4 | 400 | 3.0 |
| 5 | 600 | 3.2 |
| 6 | 800 | 5.0 |
| 7 | 1900 | 5.1 |
| 8 | 2300 | 5.2 |
| 9 | 2350 | 5.2 |
| 10 | 2400 | 5.2 |
| 11 | 2450 | 5.2 |

## MODEL GRAPH:
<img width="577" height="216" alt="image" src="https://github.com/user-attachments/assets/2a12cf17-36ca-4947-8f74-f55f4b308038" />

### LOAD REGULATION:

- X-axis: R<sub>L</sub> (Ω)
- Y-axis: V<sub>out</sub> (V)


### LINE REGULATION:

- X-axis: V<sub>in</sub> (V)
- Y-axis: V<sub>out</sub> (V)

## GRAPH (plotted from observed readings):

<img width="1650" height="675" alt="exp2_regulation" src="https://github.com/user-attachments/assets/061ef7e5-60da-4e5e-a417-39bca580a4c7" />

## CALCULATION:

**Regulated output (Zener) voltage:** V<sub>Z</sub> = 5.2 V (output stays constant at 5.2 V in both tests)

**Line regulation** (regulated region, V<sub>in</sub> = 13.2 V → 17.4 V, R<sub>L</sub> constant):

$$\text{Line regulation} = \frac{\Delta V_{out}}{\Delta V_{in}}\times100 = \frac{5.2-5.2}{17.4-13.2}\times100 = 0\ \%$$

**Load regulation** (regulated region; V<sub>NL</sub> at R<sub>L</sub> = 2450 Ω, V<sub>FL</sub> at R<sub>L</sub> = 1900 Ω):

$$\text{Load regulation} = \frac{V_{NL}-V_{FL}}{V_{FL}}\times100 = \frac{5.2-5.1}{5.1}\times100 \approx 1.96\ \%$$

**Minimum load resistance for regulation** (V<sub>in</sub> = 11 V, R<sub>S</sub> = 1 kΩ):

$$R_{L(min)} = \frac{R_S V_Z}{V_{in}-V_Z} = \frac{1000\times5.2}{11-5.2} \approx 897\ \Omega$$

This agrees with the table: the output drops below 5.2 V when R<sub>L</sub> is less than about 0.9 kΩ.

**Zener current at the highest input** (V<sub>in</sub> = 17.4 V, R<sub>L</sub> ≈ 0.8 kΩ):

$$I_S = \frac{V_{in}-V_Z}{R_S} = \frac{17.4-5.2}{1000} = 12.2\ \text{mA},\quad I_L = \frac{5.2}{800} = 6.5\ \text{mA},\quad I_Z = I_S - I_L = 5.7\ \text{mA}$$

> **Notes on recorded data:** The R<sub>L</sub> and V<sub>in</sub> values were blank in the original record. They were worked out from the unregulated part of the readings, where \(V_{out} = V_{in}R_L/(R_L+R_S)\): R<sub>L</sub> ≈ 0.69–0.8 kΩ and V<sub>in</sub> ≈ 11 V. Replace them with your actual settings if they differ. The load resistance column only makes sense in **Ω**, not KΩ, so the unit was corrected.

## RESULT:

Thus the working of Zener diode as Voltage Regulator is implemented and verified.

- Regulated output voltage V<sub>Z</sub> = 5.2 V
- Line regulation (V<sub>in</sub> 13.2 V → 17.4 V) = 0 %
- Load regulation (R<sub>L</sub> 1.9 kΩ → 2.45 kΩ) ≈ 1.96 %
- Minimum load resistance for regulation ≈ 0.9 kΩ (at V<sub>in</sub> = 11 V)
