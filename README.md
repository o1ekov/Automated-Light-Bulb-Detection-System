# Automated-Light-Bulb-Detection-System
An LM324N op-amp copmarator circuit that lights a green LED brightly when a photoresistor detects a working light bulb. If the bulb is defective, the LED stays off.

![Prototype](images/Built_circuit.JPG)

## Motivation
A bulb-tester I saw in a video lit its LED only faintly. This project redesigns the circuit so that the LED is driven at about 10 mA and is clearly visible.

## How it works
- A photoresistor and a resistor form a voltage divider on the op-amp's non-inverting input (V+).
- A second divider (10 $$\text{k}\Omega$$ / 10 $$\text{k}\Omega$$) sets a 4.5 V threshold on the inverting input (V-), so only one 9 V supply is needed.
- A working light bulb lowers the photoresistor's resistance (4.4 $$\text{k}\Omega$$ to 1.1 $$\text{k}\Omega$$), so V+ raises from 3 V to 6 V, above the threshold. The output goes high and the LED turns on.

![Schematic](schematic/Schem.png)

## Results 

| Node | Simulated (ON) | Measured (ON) |
|------|----------------|---------------|
| Op-amp output | 7.94 V | 7.31 |
| V+ (photoresistor divider) | 6.00 V | 6.01 V |
| LED current | 12 mA | 10 mA |

With the bulb off, the LED current was about 0 A in both simulation and the prototype.

The small differences come from using an LT1014 in simulation vs. an LM324N on the breadboard, LED forward voltage, and resistor tolerances.

## Parts List
- LM324N op-amp
- Photoresistor
- 10 $$\text{k}\Omega$$ resistor, 1 $$\text{k}\Omega$$ resistors (x2), 220 $$\Omega$$ resistors (x3)
- B103 potentiometer (adjustable threshold)
- 104 ceramic capacitor (decoupling)
- Green LED
- 9 V AC/DC adapter and barrel jack
- Breadboard and jumper wires

## Repository Contents
- 'report/':        full project report (PDF)
- 'simulation/':    LTspice files for both cases
- 'schematic/':     KiCad schematic
- 'images/':        photos

## How to run simulations
Open '.asc' files in LTspice and run the operating point analysis.

## Tools
LTspice, KiCad, Latex

## Author
Oleksandr Kovalchuk

## License
MIT

