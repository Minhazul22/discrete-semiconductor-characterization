# Discrete Semiconductor Characterization

*Electronics II · Hamburg University of Applied Sciences (HAW Hamburg)*

Two bench experiments explored how transistors control current and amplify small signals.

## BS108 MOSFET · Transfer curve

**How does drain current change with gate-to-source voltage?**

We varied the gate-to-source voltage and used an oscilloscope to measure the voltage across a shunt resistor. We calculated the drain current at each point using Ohm’s law.

`Drain current = Voltage across the shunt / Shunt resistance`

We plotted three transfer curves on the same axes to compare **bench measurements**, **circuit simulation** and **calculations based on datasheet parameters**.

## BC546A · Differential amplifier

**How does the amplifier respond to a signal shared by both inputs?**

A Pt100 temperature sensor bridge produces a small voltage difference between its outputs. We measured two types of gain to see how the amplifier responds to that difference and to disturbances on both inputs.

| Gain | What we varied | What it shows |
| --- | --- | --- |
| Differential | Voltage difference at a fixed average voltage | Amplification of the sensor signal |
| Common-mode | Both input voltages by the same amount | Sensitivity to shared disturbances |

**Lab reports** will follow with measurement plots and detailed calculations.
