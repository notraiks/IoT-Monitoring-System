# PLAYD: Passenger Tracking and Notification System

### Modernizing School Bus Loading Operations Using RFID
<p align="center">
  <img src="./images/playd2.png" alt="Left Image" width="250" />
  <img src="./images/playd3.png" alt="Center Image" width="250" />
  <img src="./images/playd1.png" alt="Right Image" width="250" />
</p>

An RFID-based hardware prototype that tracks students boarding and departing a school bus, notifies parents by SMS, and uses an automated gate barrier to prevent overloading and tailgating.

> Originally developed as a Grade 12 STEM research project (3I – Work Immersion) at the **University of Cebu Lapu-Lapu and Mandaue**, February 2023.

---

## Overview

The prototype was tested against the hypothesis that RFID tracking offers a significant improvement in accuracy and efficiency over manual, list-based tracking.

## Features

- 🪪 RFID tap-in / tap-out passenger tracking
- 📩 SMS parent notification via GSM (SIM900A)
- 🚧 Automated gate barrier (digital servo) to deter tailgating
- 🕒 RTC-synced timestamps (DS1307), logged to a microSD card
- 📺 16x2 I2C LCD for live status
- 🔔 Buzzer + LED overload alert when bus reaches capacity

## System Design

### Internal Design
<img src="./images/internal.png" alt="Image" width="500" />


Layout of the enclosure showing the Arduino Mega 2560, RFID (RC522) reader, SIM900A GSM module, RTC module, microSD module, LCD, and status LEDs.

### External Design
<img src="./images/external.png" alt="Image" width="500" />

Main unit enclosure.

### Gate Barrier Design
<img src="./images/gate.png" alt="Image" width="500" />

Servo-actuated arm barrier mounted beside the unit.

## Hardware & Components

| Component | Qty | Unit Price | Total |
|---|---|---|---|
| Arduino Mega 2560 | 1 | ₱860.00 | ₱860.00 |
| RC522 RFID Module (w/ card & tag) | 1 | ₱150.00 | ₱150.00 |
| RC522 RFID Tag | 4 | ₱20.00 | ₱80.00 |
| LCD 16x2 with I2C | 1 | ₱200.00 | ₱200.00 |
| Breadboard / Stripboard | 1 | ₱100.00 | ₱100.00 |
| Resistor | 20 | ₱1.00 | ₱20.00 |
| 10mm LEDs (Red, Green) | 2 | ₱15.00 | ₱30.00 |
| Jumper wires | 60 | ₱5.00 | ₱300.00 |
| Buzzer | 1 | ₱50.00 | ₱50.00 |
| Sintra board | 2 | ₱235.00 | ₱470.00 |
| PC board (13cm x 25cm) | 1 | ₱100.00 | ₱100.00 |
| SIM900A GSM Module | 1 | ₱570.00 | ₱570.00 |
| Micro SD Card Module | 1 | ₱250.00 | ₱250.00 |
| SD Card | 1 | ₱250.00 | ₱250.00 |
| RTC DS1307 Module | 1 | ₱300.00 | ₱300.00 |
| Male & female headers | 1 | ₱80.00 | ₱80.00 |
| Digital servo motor | 1 | ₱1,550.00 | ₱1,550.00 |
| Stranded wire (1m) | 7 | ₱20.00 | ₱140.00 |
| **Total (as built)** | | | **₱5,400.00** |

## Schematic Diagram
<img src="./images/schematic.png" alt="Image" width="500" />

Full wiring diagram connecting the Arduino Mega to the RFID reader, GSM module, RTC, microSD module, LCD, LEDs, buzzer, and servo.

## How It Works

1. A student taps their RFID tag on the RC522 reader mounted at the bus entrance.
2. The Arduino Mega reads the tag ID, pulls the current time from the RTC, and writes a boarding/departure record to the microSD card.
3. The LCD displays a confirmation, and the gate barrier servo opens briefly to let the student through, then closes.
4. The SIM900A GSM module sends an SMS to the parent's registered number noting the boarding or departure event.
5. If the tracked passenger count reaches the bus's set capacity, a buzzer and red LED signal to the driver that the bus is full.

## Testing & Results

The scanner and gate barrier were each tested across three rounds with a group of student participants.

| Test | Result |
|---|---|
| RFID scan success rate | 100% (all tags read successfully across all rounds) |
| Typical scan-to-log delay | ~2–3 seconds (occasional outliers up to 7s) |
| Gate barrier open delay | ~2–5 seconds after a successful scan |
| microSD logging | Successful on every scan |
| RTC accuracy | Synced correctly with UTC time |

Overall, the RFID scanning, timestamp logging, and gate barrier mechanism performed reliably and consistently across all testing rounds.


## Actual Prototype
<p align="center">
  <img src="./images/pro1.png" alt="Left Image" width="450" />
  <img src="./images/pro2.png" alt="Center Image" width="450" />
</p>