# Exp. No.: 1 – V-I Characteristics of Zener Diode

## Aim

To study and plot the forward and reverse V-I characteristics of a Zener diode.

## Apparatus Required

| S.No | Apparatus | Range / Specification | Quantity |
|---|---|---|---|
| 1 | Zener Diode | 5.8 V | 1 |
| 2 | Resistor | 1 kΩ | 1 |
| 3 | Voltmeter | 0–1 V, 0–30 V | Each 1 |
| 4 | Ammeter | 0–30 mA, 0–100 mA | Each 1 |
| 5 | Dual Regulated Power Supply | 0–30 V | 1 |

## Theory

A Zener diode is a semiconductor device designed to operate in the reverse breakdown region.

In forward bias, it behaves like a normal PN junction diode. In reverse bias, a small current flows until the breakdown voltage is reached. Beyond this voltage, the reverse current increases rapidly while the voltage remains nearly constant.

### Types of Breakdown

- **Zener Breakdown:** Occurs due to a strong electric field across the junction.
- **Avalanche Breakdown:** Occurs due to the multiplication of charge carriers through impact ionization.

Zener diodes are commonly used in voltage regulation and protection circuits.

## Circuit Diagram

### Forward Bias

<img width="613" height="202" alt="image" src="https://github.com/user-attachments/assets/2306ccc9-736e-4b36-94b9-1f93f608a88c" />

### Reverse Bias

<img width="800" height="305" alt="image" src="https://github.com/user-attachments/assets/f0b24d71-099b-4a3d-b3cb-dc3d9e5a70e0" />

## Formula Used

**Forward Resistance:**

Rꜰ = ΔVꜰ / ΔIꜰ (Ω)

**Reverse Resistance:**

Rʀ = ΔVʀ / ΔIʀ (Ω)

Where:

- Vꜰ = Forward voltage
- Iꜰ = Forward current
- Vʀ = Reverse voltage
- Iʀ = Reverse current

## Procedure

### Forward Bias

1. Make the connections as per the circuit diagram.
2. Switch on the regulated power supply.
3. Increase the forward voltage gradually.
4. Note the corresponding forward current.
5. Tabulate the observed readings.
6. Plot the graph between Vꜰ and Iꜰ.
7. Calculate the forward resistance and locate the Q-point.

### Reverse Bias

1. Make the connections as per the reverse bias circuit diagram.
2. Switch on the regulated power supply.
3. Gradually increase the reverse voltage.
4. Record the corresponding reverse current.
5. Observe the rapid increase in current near the breakdown voltage.
6. Tabulate the observed readings.
7. Plot the graph between Vʀ and Iʀ.
8. Determine the Zener breakdown voltage and reverse resistance.

## Observation Table

| S.NO | Forward Voltage (V) | Forward Current (mA) | Reverse Voltage (V) | Reverse Current (mA) |
|---|---|---|---|---|
| 1 | 0.1 | 0 | 1.0 | 0.5 |
| 2 | 0.2 | 0.4 | 2.3 | 1.0 |
| 3 | 0.3 | 1.0 | 3.5 | 5.0 |
| 4 | 0.4 | 2.0 | 3.8 | 8.5 |
| 5 | 0.5 | 3.0 | 4.0 | 15.5 |
| 6 | 0.6 | 5.4 | 4.1 | 20.5 |
| 7 | 0.7 | 15.8 | 4.2 | 28.0 |

## Model Graph
<img width="720" height="350" alt="image" src="https://github.com/user-attachments/assets/e9188c12-6b97-47ac-a1e2-673f43514bb3" />

## Graph (plotted from observed readings)


<img width="1200" height="825" alt="exp1_zener_vi" src="https://github.com/user-attachments/assets/1a0e0126-f157-4f53-8023-23a067174ce3" />

## Calculations

**Forward resistance** (taken on the steep part of the forward curve, between 0.6 V and 0.7 V):

$$R_F = \frac{\Delta V_F}{\Delta I_F} = \frac{0.7 - 0.6}{(15.8 - 5.4)\times10^{-3}} = \frac{0.1}{10.4\times10^{-3}} \approx 9.6\ \Omega$$

**Reverse (dynamic Zener) resistance** (in the breakdown region, between 4.1 V and 4.2 V):

$$R_R = \frac{\Delta V_R}{\Delta I_R} = \frac{4.2 - 4.1}{(28.0 - 20.5)\times10^{-3}} = \frac{0.1}{7.5\times10^{-3}} \approx 13.3\ \Omega$$

**Forward cut-in voltage:** the forward current starts rising steeply at about 0.6 V, so the cut-in voltage is about 0.6 V.

**Zener breakdown voltage:** the reverse current rises sharply after about 3.8–4.0 V and the voltage stays near 4.0–4.2 V. Extending the straight breakdown line down to \(I_R = 0\) gives ≈ 3.8 V. So **V<sub>Z</sub> ≈ 4.0 V**.

| Parameter | Value |
|---|---|
| Forward Resistance (Rꜰ) | ≈ 9.6 Ω |
| Reverse (Zener) Resistance (Rʀ) | ≈ 13.3 Ω |
| Forward Cut-in Voltage | ≈ 0.6 V |
| Zener Breakdown Voltage | ≈ 4.0 V |

> **Note:** The apparatus list says the Zener diode is 5.8 V, but the readings show breakdown at about 4 V. Check which diode was actually used. The calculated values above come from the recorded readings.

## Precautions

- Verify the circuit connections before switching on the power supply.
- Increase the supply voltage gradually.
- Maintain the correct polarity of the diode.
- Use a series resistor to limit the current.
- Do not exceed the rated current of the Zener diode.
- Convert current from mA to A while calculating resistance.

## Applications

- Voltage regulation
- Overvoltage protection
- Voltage reference circuits
- Clipping circuits

## Result

Thus, the forward and reverse V-I characteristics of the Zener diode were studied and plotted.

- Forward resistance R<sub>F</sub> ≈ 9.6 Ω
- Reverse (Zener) resistance R<sub>R</sub> ≈ 13.3 Ω
- Forward cut-in voltage ≈ 0.6 V
- Zener breakdown voltage V<sub>Z</sub> ≈ 4.0 V

