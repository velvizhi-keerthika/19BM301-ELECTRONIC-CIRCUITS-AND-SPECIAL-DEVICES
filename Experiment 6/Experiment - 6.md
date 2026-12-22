# Exp. No.: 6 – UJT RELAXATION OSCILLATOR

**Date:** 27.10.2025

## AIM:

To construct and verify the UJT relaxation oscillator and its output waveform.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | UJT | 2N2646 | 1 |
| 2 | Resistor | 1KΩ | 2 |
| 3 | Regulated Power Supply | DUAL (0-30) V | 1 |
| 4 | Voltmeter | (0-30) V | 2 |
| 5 | Ammeter | (0-30) mA | 1 |
| 6 | Bread Board | - | As Required |
| 7 | Connecting Wires | - | 1 |
| 8 | Resistor (timing, R) | 10 KΩ (or 10–47 KΩ pot) | 1 |
| 9 | Resistor (R<sub>1</sub>, base-1) | 100 Ω | 1 |
| 10 | Capacitor (C) | 0.1 μF, 0.22 μF, 0.47 μF | 1 each |
| 11 | CRO with probes | Dual channel, 20 MHz | 1 |

> Items 8–11 were added because a relaxation oscillator needs a timing RC network and a CRO. One of the 1 KΩ resistors is used as R<sub>2</sub> (base-2). R<sub>1</sub> is kept at 100 Ω: a 1 KΩ resistor at B1 raises the valley voltage and can stop the oscillation.

## CIRCUIT DIAGRAM:

<img width="926" height="717" alt="WhatsApp Image 2026-12-19 at 2 13 05 PM" src="https://github.com/user-attachments/assets/1ce84242-3aa1-4880-b909-ad3735c8c885" />


## UJT PIN DETAILS:
<img width="1350" height="630" alt="pin details" src="https://github.com/user-attachments/assets/5c081fe2-2c88-42ee-a424-551f1afb0e26" />

- **E** – Emitter (pin 1, next to the tab), **B1** – Base 1 (pin 2), **B2** – Base 2 (pin 3)
- **Multimeter check:** B1–B2 reads about 4.7–9.1 kΩ in both directions (R<sub>BB</sub>). E–B1 and E–B2 behave like diodes: they conduct with the meter's + lead on E.

## THEORY:

The UJT sweep circuit is as shown in diagram. We studied that a UJT is OFF as long as VE < VP, the peak voltage. Hence initially when UJT is OFF the capacitor 'C' charges through resistor from the supply. It is seen that when the capacitor discharges and its voltage falls, when voltage reaches the valley point the UJT becomes OFF. The capacitor again charges up to VP. The cycle of charging and discharging is repeated and as a result a sawtooth waveform of voltage across 'C' is generated.

A UJT (uni-junction transistor) is a three-terminal semiconductor switching device. It has one P-N junction: a P-type emitter alloyed into a lightly doped N-type silicon bar, with ohmic contacts B1 and B2 at the two ends of the bar. When the emitter is open, the bar acts as a resistive divider (R<sub>BB</sub> = R<sub>B1</sub> + R<sub>B2</sub>). The fraction of V<sub>BB</sub> that appears at the emitter junction is the **intrinsic stand-off ratio**

$$\eta = \frac{R_{B1}}{R_{B1}+R_{B2}}$$

The emitter junction stays reverse-biased, and the UJT stays OFF, until the emitter voltage reaches the **peak-point voltage**

$$V_P = \eta V_{BB} + V_D \qquad (V_D \approx 0.6\text{–}0.7\ \text{V})$$

When V<sub>E</sub> reaches V<sub>P</sub>, holes are injected into the E–B1 region and R<sub>B1</sub> drops sharply. In this **negative-resistance region**, V<sub>E</sub> falls as I<sub>E</sub> rises. The capacitor then discharges quickly through E–B1 and R<sub>1</sub>, which produces a sharp positive pulse at B1 and a negative-going pulse at B2. When V<sub>C</sub> falls to the valley voltage V<sub>V</sub>, the UJT turns OFF and C charges again through R.

The circuit oscillates only if the timing resistor satisfies

$$\frac{V_{BB}-V_V}{I_V} < R < \frac{V_{BB}-V_P}{I_P}$$

For the values used: \(\dfrac{12-2}{4\ \text{mA}} = 2.5\ \text{k}\Omega < 10\ \text{k}\Omega < \dfrac{12-7.5}{5\ \mu A} = 900\ \text{k}\Omega\), so the circuit oscillates.

## FORMULA USED:

**Time period** (discharge time neglected):

$$T = RC\,\ln\!\left(\frac{1}{1-\eta}\right) = 2.303\,RC\,\log_{10}\!\left(\frac{1}{1-\eta}\right)$$

**Frequency of oscillation:**

$$f = \frac{1}{T}$$

**Practical period** (from the CRO):

$$T_{prac} = T_{charge} + T_{discharge}, \qquad f_{prac} = \frac{1}{T_{prac}}$$

Where,

- R = timing resistance (Ω), C = timing capacitance (F)
- η = intrinsic stand-off ratio (0.56–0.75 for 2N2646; typical 0.65 used)
- V<sub>P</sub> = peak-point voltage, V<sub>V</sub> = valley-point voltage

## PROCEDURE:

1. Identify the UJT pins (E, B1, B2) using the pin diagram or a multimeter.
2. Make the connections as per the circuit diagram: R = 10 kΩ, C = 0.1 μF, R<sub>1</sub> = 100 Ω, R<sub>2</sub> = 1 kΩ.
3. Switch on the power supply and set V<sub>BB</sub> = 12 V.
4. Connect the CRO across the capacitor (emitter to ground). Observe the sawtooth waveform and note its peak voltage V<sub>P</sub>, valley voltage V<sub>V</sub>, charging time and discharging time.
5. Move the CRO probe to B1 and then to B2. Note the amplitude and width of the pulses.
6. Repeat the steps for C = 0.22 μF and 0.47 μF, or vary R with the potentiometer.
7. Calculate the theoretical time period and compare it with the practical value.
8. Draw the waveforms on graph sheets with the same time axis.

## MODEL GRAPH:
<img width="1350" height="1125" alt="exp6_ujt_waveforms" src="https://github.com/user-attachments/assets/9c6da0ce-99b3-4914-9e82-d6f23529e4f4" />

- **V<sub>C</sub> (emitter):** sawtooth (exponential rise from V<sub>V</sub> to V<sub>P</sub>, then a fast fall)
- **V<sub>B1</sub>:** sharp positive trigger pulses, one each time the capacitor discharges
- **V<sub>B2</sub>:** negative-going pulses at the same instants

## TABULATION:

V<sub>BB</sub> = 12 V, R<sub>1</sub> = 100 Ω, R<sub>2</sub> = 1 kΩ, η = 0.65 (typical)

| S.NO | R (kΩ) | C (μF) | Theoretical T (ms) | Theoretical f (Hz) | Sweep amplitude V<sub>P</sub> − V<sub>V</sub> (V) | Charging time T<sub>c</sub> (ms) | Discharging time T<sub>d</sub> (μs) | Practical T (ms) | Practical f (Hz) |
|---|---|---|---|---|---|---|---|---|---|
{table6}

> **Important:** No CRO readings were recorded for this experiment, so the "practical" columns above are **expected values**. They were calculated from a circuit model of the 2N2646 using typical datasheet values (R<sub>BB</sub> = 7 kΩ, η = 0.65, V<sub>V</sub> ≈ 2 V), which gives V<sub>P</sub> ≈ 7.5 V. They are **not measurements**. Replace them with your own CRO readings. The practical period comes out shorter than the textbook formula because the capacitor charges from V<sub>V</sub> (about 2 V), not from 0 V: \(T_c = RC\ln\frac{V_{BB}-V_V}{V_{BB}-V_P}\).

## CALCULATION:

For R = 10 kΩ, C = 0.1 μF, η = 0.65:

$$T = RC\,\ln\!\left(\frac{1}{1-\eta}\right) = 10\times10^{3}\times0.1\times10^{-6}\times\ln\!\left(\frac{1}{1-0.65}\right) = 1\times10^{-3}\times1.0498 = 1.05\ \text{ms}$$

$$f = \frac{1}{T} = \frac{1}{1.05\times10^{-3}} \approx 953\ \text{Hz}$$

Peak-point voltage (including the 1 kΩ and 100 Ω base resistors):

$$I_{BB} = \frac{V_{BB}}{R_2+R_{BB}+R_1} = \frac{12}{8100} = 1.48\ \text{mA}, \qquad V_P = I_{BB}(R_{B1}+R_1) + V_D = 1.48\times10^{-3}\times4650 + 0.6 \approx 7.5\ \text{V}$$

Expected practical charging time:

$$T_c = RC\ln\frac{V_{BB}-V_V}{V_{BB}-V_P} = 1\times10^{-3}\times\ln\frac{12-2}{12-7.5} \approx 0.80\ \text{ms}$$

## PRECAUTIONS:

1. Identify the UJT terminals correctly before connecting; interchanging B1 and B2 changes η.
2. Do not use a timing resistor below about 2.5 kΩ, or the UJT will latch ON and stop oscillating.
3. Keep the supply voltage within the UJT rating (V<sub>B2B1</sub> ≤ 35 V).
4. Use the CRO in DC coupling mode to see the true V<sub>P</sub> and V<sub>V</sub> levels.
5. Avoid loose connections on the breadboard.

## APPLICATIONS:

- Sawtooth/sweep generator for CRO time-bases
- Trigger pulse generator for SCRs and TRIACs (phase control, light dimmers, motor speed control)
- Timing circuits and low-frequency pulse generators
- Pacemaker-style pulse circuits and biomedical stimulator timing stages

## RESULT:

Thus the UJT relaxation oscillator was constructed and its output waveforms were observed: a sawtooth across the capacitor, positive trigger pulses at B1 and negative pulses at B2.

- Theoretical time period (R = 10 kΩ, C = 0.1 μF, η = 0.65): T = 1.05 ms, f ≈ 953 Hz
- Expected practical value (circuit model): T ≈ 0.82 ms, f ≈ 1.2 kHz, sweep amplitude ≈ 5.5 V (V<sub>P</sub> ≈ 7.5 V, V<sub>V</sub> ≈ 2 V)
- The frequency varies inversely with RC, which verifies \(T \propto RC\).
