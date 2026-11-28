# Li-Fi Text Communication System

### Arduino-based text transmission using visible light

A university IoT prototype that sends short text messages through LED light pulses. One Arduino Uno encodes text from the Serial Monitor; a second Arduino reads the light signal through a solar panel and displays the decoded message on a 16×2 I2C LCD.

**Arduino Uno · C/C++ · Visible-light communication · Solar-panel receiver · I2C LCD**

![Li-Fi prototype setup](media/circuit_photos/full_setup.jpeg)

## Overview

This project explores a simple, one-way optical communication link using low-cost hardware. It includes transmitter and receiver firmware, wiring and calibration notes, circuit photographs, recorded test results, presentations, and project posters.

Developed for **FWPM Internet of Things, TH Rosenheim, Summer Semester 2026** by **Jeel Sidpara and Aatman Sabhaya**.

## How it works

```text
Text entered in Serial Monitor
             |
Arduino transmitter: character -> 8-bit value
             |
LED pulses: ON = 1, OFF = 0
             |
Visible-light channel
             |
Solar panel -> Arduino analog input -> threshold detection
             |
Decoded characters -> 16×2 I2C LCD
```

The final transmitter sends a start pulse, eight data bits from most significant to least significant, and an inter-character gap. A null character marks the end of a message. The receiver uses a fixed light threshold to reconstruct characters.

![System architecture](docs/architecture/final_system_architecture.png)

## Features

- Text input through the Arduino Serial Monitor.
- LED ON/OFF modulation with 200 ms data-bit intervals.
- Solar-panel light sensing and threshold-based bit detection.
- Decoded text displayed across two LCD rows, up to 32 visible characters.
- Earlier ON/OFF and sensor test sketches for staged hardware bring-up.
- Calibration, testing, troubleshooting, and project documentation.

## Hardware

| Component | Quantity | Purpose |
| --- | ---: | --- |
| Arduino Uno | 2 | Transmitter and receiver |
| LED with current-limiting resistor | 1 set | Optical transmitter |
| Solar panel | 1 | Light sensor |
| 16×2 LCD with I2C backpack | 1 | Message output |
| Jumper wires and USB power cables | As needed | Wiring and power |

### Connections

| Side | Component connection | Arduino Uno pin |
| --- | --- | --- |
| Transmitter | LED circuit, with current-limiting resistor | D13 and GND |
| Receiver | Solar panel positive | A3 |
| Receiver | Solar panel negative | GND |
| Receiver | LCD VCC / GND | 5V / GND |
| Receiver | LCD SDA / SCL | A4 / A5 |

Circuit details and calibration notes are in [docs/hardware](docs/hardware).

## Setup and run

1. Clone or download this repository:

   ```bash
   git clone https://github.com/Aatmanium/arduino-lifi-text-transmission.git
   cd arduino-lifi-text-transmission
   ```

2. Open the Arduino IDE and install the **LiquidCrystal I2C** library by Frank de Brabander using Library Manager. The receiver includes `Wire.h` and `LiquidCrystal_I2C.h`.
3. Assemble the transmitter and receiver circuits using the wiring above.
4. Open [the final receiver sketch](src/receiver/Final_Solar_LCD_Message_Receiver/Final_Solar_LCD_Message_Receiver.ino), select **Arduino Uno** and its port, then upload it to the receiver board.
5. Open [the final transmitter sketch](src/transmitter/Final_Message_Transmitter/Final_Message_Transmitter.ino), select the other board's port, then upload it.
6. Place the LED directly in front of the solar panel, approximately **1–2 cm** apart, under stable indoor lighting.
7. Open the transmitter's Serial Monitor at **9600 baud** with **Newline** selected. Send a short message such as `A` or `HI` and observe the receiver LCD.

### Calibration

The recorded demonstration used:

| Setting | Value |
| --- | --- |
| LED OFF analog reading | Approximately 350 |
| LED ON analog reading | Approximately 600 |
| Receiver threshold | 500 |
| Data-bit interval | 200 ms |
| LCD I2C address | `0x27` |

The threshold is specific to the measured lighting and alignment. Recalibrate it for a different setup using [the receiver calibration guide](docs/testing/receiver_threshold_calibration.md).

## Recorded results and limitations

The project test report records successful ON/OFF detection and short messages including `A`, `HI`, and `HELLO`. Longer-message testing remains pending, and the report also calls for repeated verification of short-message transmission.

- Demonstrated at approximately **1–2 cm**, with direct alignment and controlled indoor lighting.
- Uses **200 ms per data bit**; framing adds overhead, so message throughput is lower than the raw 5-bit/s data-bit rate.
- Ambient light and solar-panel response affect reception.
- Long messages are sensitive to timing drift.
- One-way communication, with no acknowledgment, checksum, error correction, or retransmission.
- LCD output is limited to two rows of 16 characters.

These are recorded hardware observations from the university project. See [final test results](tests/final_test_results.md), [range and lighting tests](tests/range_alignment_ambient_light.md), and [troubleshooting and lessons learned](docs/troubleshooting/troubleshooting_limitations_lessons.md).

## Circuit photographs

| Transmitter | Receiver | LCD output |
| --- | --- | --- |
| ![Transmitter circuit](media/circuit_photos/transmitter_circuit.jpeg) | ![Receiver circuit](media/circuit_photos/receiver_circuit.jpeg) | ![LCD output](media/circuit_photos/lcd_output.jpeg) |

## Repository structure

```text
src/
  transmitter/       Final message transmitter and earlier test sketches
  receiver/          Final LCD receiver and earlier sensor/receiver sketches
docs/
  architecture/      Architecture notes and system diagram
  hardware/          Wiring, components, calibration, and transmission notes
  testing/           Test and calibration procedures
  troubleshooting/   Limitations and lessons learned
  presentations/     Final and milestone presentation PDFs
media/
  circuit_photos/    Hardware setup and output photographs
  posters/           A1 and A3 posters in PDF, PNG, and PowerPoint formats
tests/               Recorded hardware test results
```

Some documents describe earlier milestones. Use the **Final_Message_Transmitter** and **Final_Solar_LCD_Message_Receiver** sketches for the final text-transmission prototype.

## Presentations and posters

- [Final project presentation](docs/presentations/Final_presentation_IoT_group4_LiFi.pdf)
- [First interim presentation](docs/presentations/IoT_interim_presentation_1_group4_LiFi.pdf)
- [Second interim presentation](docs/presentations/IoT_interim_presentation_2_group4_LiFi.pdf)
- [A3 poster PDF](media/posters/LiFi_Poster_A3.pdf)
- [A1 poster PDF](media/posters/LiFi_Poster_A1.pdf)

![Li-Fi project poster](media/posters/LiFi_Poster_A3.png)

## Team and contributions

| Team member | Contribution |
| --- | --- |
| Jeel Sidpara | Testing, hardware prototype, project documentation, and GitLab work items |
| Aatman Sabhaya | Transmitter and receiver circuit assembly, testing support, and Arduino Uno environment setup |

Original project documentation and team attribution are preserved. Published on [Aatmanium's GitHub](https://github.com/Aatmanium) as a university project portfolio.
