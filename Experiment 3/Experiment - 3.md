# Exp. No.: 3 – CHARACTERISTICS OF JFET

**Date:** 

## AIM:

To plot the drain and transfer characteristics of JFET, to find drain resistance, Trans-conductance, pinch off voltage, I<sub>DSS</sub> and also to simulate the same using MULTISIM software.

## APPARATUS REQUIRED:

| S.NO | ITEM | SPECIFICATION | QTY |
|---|---|---|---|
| 1 | FET BFW10 | BFW10 | 1 |
| 2 | Resistors | 100KΩ<br>1KΩ | 1<br>1 |
| 3 | Regulated dual power supply | (0-30) V | 1 |
| 4 | Voltmeters | (0-30) V, (0-10) V | Each 1 |
| 5 | Ammeters | (0-30) mA | 1 |
| 6 | Bread board & connecting wires | - | |

## THEORY:

Field effect transistor is a semiconductor device that depends for its operation on the control of current by an electric field. Its operation depends on the flow of majority carriers only. It is therefore a unipolar device. It exhibits a high input resistance. An N-channel JFET consists of a N-type bar is sandwiched between two heavily doped P-type regions. Due to the concentration gradient, the depletion region is formed. On both sides of the semiconductor bar the ohmic contacts are made. One terminal is called source & other is called drain. Both the p-type regions are connected together.

## PROCEDURE:

### DRAIN CHARACTERISTICS

1. Connections are made as per the circuit diagram.
2. Gate – source voltage V<sub>GS</sub> is kept constant (say -1V), drain voltage V<sub>DS</sub> is varied in steps of 1V and the corresponding drain current I<sub>D</sub> values are tabulated.
3. The above procedure is repeated for V<sub>GS</sub> = -2V, 0V.
4. The graph is plotted V<sub>DS</sub> and I<sub>D</sub> for a constant V<sub>GS</sub>.
5. The drain resistance is found from the graph.

$$r_d = \frac{\Delta V_{DS}}{\Delta I_D}$$

### TRANSFER CHARACTERISTICS

1. Connections are made as per the circuit diagram.
2. Drain – source voltage V<sub>DS</sub> is kept constant (say 5V), the gate – source voltage V<sub>GS</sub> is varied in steps of 1V (-VE voltage) and the corresponding drain current I<sub>D</sub> values are tabulated.
3. The above procedure is repeated for V<sub>DS</sub> = 10V, 15V.
4. Graph is plotted between V<sub>GS</sub> and I<sub>D</sub> for a constant V<sub>DS</sub>.
5. The transconductance is found from the graph.

$$g_m = \frac{\Delta I_D}{\Delta V_{GS}}$$


## CIRCUIT DIAGRAM:
<img width="747" height="330" alt="Untitled Design" src="https://github.com/user-attachments/assets/b04ee8a8-720f-47bd-92cc-7b146c746e64" />


## DRAIN CHARACTERISTICS:

| S.NO | VDS (V) at VGS = 0V | ID (mA) at VGS = 0V | VDS (V) at VGS = -1V | ID (mA) at VGS = -1V | VDS (V) at VGS = -2V | ID (mA) at VGS = -2V |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 \* |
| 2 | 2.5 | 2 | 2.5 | 1.6 | 2.5 | 2 |
| 3 | 5 | 4 | 5 | 3.5 | 5 | 2.5 |
| 4 | 5.5 | 5.2 | 5.5 | 4 | 5.5 | 2.5 |
| 5 | 10 | 5.9 | 10 | 4 | 10 | 2.5 |
| 6 | 10.5 | 6 | 10.5 | 4 | 10.5 | 2.5 |
| 7 | 15 | 6 | 15 | 4 | 15 | 2.5 |
| 8 | 15.5 | 6 | 15.5 | 4 | 15.5 | 2.5 |

## TRANSFER CHARACTERISTICS:

V<sub>DS</sub> = 3V

| S.NO | V<sub>GS</sub> (V) | I<sub>D</sub> (mA) |
|---|---|---|
| 1 | 0 | 4 |
| 2 | -1 | 3.3 |
| 3 | -2 | 2.5 |
| 4 | -4 | 1.2 |
| 5 | -6 | 0 |

\* Recorded as 2 mA. With V<sub>DS</sub> = 0 the drain current must be 0, so this is taken as a recording error and corrected to 0. V<sub>GS</sub> was also recorded without its sign. For an N-channel JFET the gate is reverse-biased, so V<sub>GS</sub> is negative.

## MODEL GRAPH:
<img width="562" height="322" alt="image" src="https://github.com/user-attachments/assets/61550140-6a0d-4c0c-b450-ab13a33a563b" />

## GRAPH (plotted from observed readings):

<img width="1650" height="675" alt="exp3_jfet" src="https://github.com/user-attachments/assets/84d472b9-0141-494a-a631-787720639363" />

## CALCULATION:

### A) Drain Resistance:

$$r_d = \left.\frac{\Delta V_{DS}}{\Delta I_D}\right|_{V_{GS}\,=\,constant}$$

Taken in the saturation region of the V<sub>GS</sub> = 0 V curve, from V<sub>DS</sub> = 10 V to 15 V:

$$r_d = \frac{15-10}{(6.0-5.9)\times10^{-3}} = \frac{5}{0.1\times10^{-3}} = 50\ \text{k}\Omega$$

### B) Transconductance:

$$g_m = \left.\frac{\Delta I_D}{\Delta V_{GS}}\right|_{V_{DS}\,=\,constant}$$

Taken from the transfer characteristic (V<sub>DS</sub> = 3 V), from V<sub>GS</sub> = 0 V to −2 V:

$$g_m = \frac{(4.0-2.5)\times10^{-3}}{0-(-2)} = \frac{1.5\times10^{-3}}{2} = 0.75\ \text{m}\mho$$

### C) Amplification Factor:

$$\mu = g_m r_d = 0.75\times10^{-3}\times50\times10^{3} = 37.5$$

### D) Pinch-off Voltage and I<sub>DSS</sub>:

- From the transfer characteristic, I<sub>D</sub> becomes 0 at V<sub>GS</sub> = −6 V. So **V<sub>GS(off)</sub> = −6 V** and the pinch-off voltage is **|V<sub>P</sub>| = 6 V**.
- From the drain characteristic, the saturation current at V<sub>GS</sub> = 0 V is **I<sub>DSS</sub> = 6 mA**.

### E) Check with Shockley's equation:

$$I_D = I_{DSS}\left(1-\frac{V_{GS}}{V_{P}}\right)^2$$

| V<sub>GS</sub> (V) | I<sub>D</sub> from equation (mA) | I<sub>D</sub> measured in saturation (mA) |
|---|---|---|
| 0 | 6.00 | 6.0 |
| −1 | \(6(1-\tfrac{1}{6})^2\) = 4.17 | 4.0 |
| −2 | \(6(1-\tfrac{2}{6})^2\) = 2.67 | 2.5 |

The measured saturation currents agree with Shockley's equation to within about 6 %.

> **Note:** The transfer readings were taken at V<sub>DS</sub> = 3 V, which is below pinch-off (ohmic region). That is why I<sub>D</sub> at V<sub>GS</sub> = 0 is 4 mA rather than I<sub>DSS</sub>, and why g<sub>m</sub> is lower than in saturation. The drain curves at V<sub>DS</sub> = 10 V give \(g_m = (5.9-4.0)/1 = 1.9\) mS, which is close to \(g_{m0} = 2I_{DSS}/|V_P| = 2\) mS. Use V<sub>DS</sub> ≥ 7 V for the transfer test to get saturation values.

## RESULT:

Thus the drain and transfer characteristics of the given JFET are drawn, the following parameters are calculated.

1. Drain Resistance = 50 KΩ
2. Trans conductance = 0.75 m mho (at V<sub>DS</sub> = 3 V)
3. Amplification factor, μ = g<sub>m</sub>r<sub>d</sub> = 37.5
4. Pinch off voltage = 6 V (V<sub>GS(off)</sub> = −6 V)
5. I<sub>DSS</sub> = 6 mA
