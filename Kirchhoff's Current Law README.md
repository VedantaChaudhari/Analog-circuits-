
# Verification of Kirchhoff's Current Law (KCL)

## Aim

To verify Kirchhoff's Current Law (KCL) by proving that the total incoming current is equal to the total outgoing current at a junction.

## Components Required

- DC Voltage Source: 5V
- Resistor R1: 1kΩ
- Resistor R2: 2.2kΩ
- Resistor R3: 3.3kΩ
- Digital Multimeter
- Connecting wires

## Circuit Description

A 1kΩ resistor is connected in series with a parallel combination of 2.2kΩ and 3.3kΩ resistors across a 5V DC supply.

The current entering the junction divides into two branches.

## Theory

Kirchhoff's Current Law (KCL) states that the total current entering a junction is equal to the total current leaving that junction.

It is based on the principle of conservation of electric charge.

### Formula

Total Incoming Current = Total Outgoing Current

IT = I2 + I3

## Calculations

Given:

V = 5V

R1 = 1000Ω

R2 = 2200Ω

R3 = 3300Ω

### 1. Parallel Equivalent Resistance

1/RP = 1/R2 + 1/R3

RP = (R2 × R3) / (R2 + R3)

RP = (2200 × 3300) / (2200 + 3300)

RP = 1320Ω

### 2. Total Resistance

RT = R1 + RP

RT = 1000 + 1320

RT = 2320Ω

### 3. Incoming Current

IT = V / RT

IT = 5 / 2320

IT = 2.155mA

### 4. Junction Voltage

VJ = IT × RP

VJ = 2.155 × 1320 / 1000

VJ = 2.845V

### 5. Current Through R2

I2 = VJ / R2

I2 = 2.845 / 2200

I2 = 1.293mA

### 6. Current Through R3

I3 = VJ / R3

I3 = 2.845 / 3300

I3 = 0.862mA

### 7. Verification of KCL

IT = I2 + I3

2.155 = 1.293 + 0.862

2.155mA = 2.155mA

Therefore, KCL is verified.

## Procedure

1. Connect a 1kΩ resistor from the positive terminal of the 5V supply to a junction.
2. Connect a 2.2kΩ resistor from the junction to ground.
3. Connect a 3.3kΩ resistor from the same junction to ground.
4. Switch ON the DC power supply.
5. Measure the voltage at the junction.
6. Calculate the incoming current through the 1kΩ resistor.
7. Measure or calculate the current through the 2.2kΩ resistor.
8. Measure or calculate the current through the 3.3kΩ resistor.
9. Add both outgoing branch currents.
10. Compare the incoming current with the total outgoing current.

## Observation Table

| Parameter | Expected Value |
|---|---:|
| Supply Voltage | 5V |
| Junction Voltage | 2.845V |
| Incoming Current | 2.155mA |
| Current through R2 (2.2kΩ) | 1.293mA |
| Current through R3 (3.3kΩ) | 0.862mA |
| Total Outgoing Current | 2.155mA |

## Result

Kirchhoff's Current Law is verified because the total incoming current is equal to the total outgoing current at the juntion.

