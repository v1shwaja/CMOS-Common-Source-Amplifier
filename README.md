# CMOS Common-Source Amplifier with Active Load

## Project Description
This project demonstrates the design, biasing, and frequency analysis of an integrated analog Common-Source (CS) amplifier using an NMOS driver (2N7002) and a PMOS active load (BSS84). By replacing a traditional passive resistor with an active current source load, the circuit achieves high intrinsic voltage gain suitable for integrated circuit (IC) designs.

## Schematic Layout
* **V_DD:** 3.3V
* **V_bias (PMOS Gate):** 2.3V
* **V_in DC Bias (NMOS Gate):** 1.3833V (Optimized via DC Sweep to prevent rail saturation)
* **AC Stimulus:** 1V Amplitude

## Simulation & Performance Metrics
* **Midband Voltage Gain ($A_v$):** ~50 dB (approx. 316x voltage amplification)
* **3dB Cutoff Frequency ($f_H$):** ~1 kHz
* **Gain-Bandwidth Product (GBW):** ~316 kHz

## Engineering Insights
1. **Operating Point Stabilization:** The high-gain region of an active-load amplifier is incredibly narrow due to high output impedance ($r_{o1} \parallel r_{o2}$). A tiny deviation in $V_{in}$ (even by a few millivolts) shifts the output node to a supply rail, crushing the gain. The operating point was successfully stabilized at $V_{in} = 1.3833\text{V}$.
2. **High-Frequency Roll-off:** The dominant pole limiting the bandwidth is primarily formed at the output node due to the combined parasitic drain capacitances ($C_{db1} + C_{db2}$) and the Miller-multiplied gate-to-drain capacitance ($C_{gd1}$).
