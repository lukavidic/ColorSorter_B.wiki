# Overview
This section provides an overview of the components used in the **Color Sorter** project. It includes the components currently available, those needed for system functionality, and the missing components that must be sourced.

# Components

## Microcontroller
![Microcontroller](https://github.com/lukavidic/ColorSorter_B/blob/project/images/PIC24FJ64GA702.png)
  - [Microcontroller Datasheet](https://github.com/lukavidic/ColorSorter_B/blob/project/docs/PIC24FJ256GA705_family_datasheet.pdf)

## Servo Motor
  - It is an essential part of the mechanical sorting process, used for moving the tiles into separate boxes after they have been sorted by color.
  - Operating voltage: 4.8 V (~5V)
  - Servo can rotate approximately 180 degrees (90 in each direction).
    The operation of the servo motor is controlled by a PWM signal generated from the control board.
    The frequency of this PWM signal is 50Hz (20ms), and the rotation angle depends on the pulse width (duty cycle) of the signal.
     - 1 ms corresponds to the leftmost position (-90°)
     - 1.5 ms corresponds to the middle position (0°)
     - 2 ms corresponds to the rightmost position (+90°).
  - [Servo Motor Datasheet](https://github.com/lukavidic/ColorSorter_B/blob/project/docs/servo_datasheet.pdf)

## Color 10 Click
![Color 10 Click](https://github.com/lukavidic/ColorSorter_B/blob/project/images/Color%2010%20Click.png)

The __Color 10 Click__ is a compact development board designed to measure ambient light in RGB and IR spectrums. It uses the __VEML3328__ sensor, which is capable of detecting light intensity across the red, green, blue, and infrared channels, offering a high-resolution output for precise color and light measurements. This Click board communicates via I2C, making it easy to integrate into various microcontroller systems. It can be used for various applications such as environmental monitoring, color sensing, and light-based user interface

- [Color 10 Click Datasheet](https://github.com/lukavidic/ColorSorter_B/blob/project/docs/Color_10_Click.pdf)
- [VEML3328 Datasheet](https://github.com/lukavidic/ColorSorter_B/blob/project/docs/VEML3328_datasheet.pdf)
<h3>Pinout Diagram:</h3>

| Notes        | Pin | MikroBUS™ | MikroBUS™ | Pin | Notes        |
|--------------|-----|-----------|-----------|-----|--------------|
|              | NC  | 1 (AN)| 16 (PWM)    | __DI__  | Data Signal Input |
|              | NC  | 2 (RST)| 15 (INT)    | __DO__  | Data Signal Output|
|              | NC  | 3 (CS)| 14 (RX)    | NC  |              |
|              | NC  | 4 (SCK)| 13 (TX)     | NC  |              |
|              | NC  | 5 (MISO)| 12 (SCL)   | __SCL__ | I2C Clock     |
|              | NC  | 6 (MOSI)| 11 (SDA)   | __SDA__ | I2C Data      |
| Power Supply | __3.3V__ | 7 (3.3V)  | 10 (5V) | __5V__   | Power Supply |
| Ground       |__GND__| 8 (GND)   | 9 (GND) |  __GND__   |Ground       |

<h3>Color 10 Click Schematics:</h3>

![Color 10 Click Schematics](https://github.com/lukavidic/ColorSorter_B/blob/project/images/Color_10_Click_Scheme.png)


## ESP8266EX - Serial Interface Wi-Fi Module
![Wi-Fi Module](https://github.com/lukavidic/ColorSorter_B/blob/project/images/ESP8266_ESP-01.png)

- [ESP8266EX Datasheet](https://github.com/lukavidic/ColorSorter_B/blob/project/docs/ESP8266EX.PDF)
  
## LED Light
![Microcontroller](https://github.com/lukavidic/ColorSorter_B/blob/project/images/LED.png)

The HS-F08A module is a compact Light-Emitting Diode component designed for educational and prototyping purposes. It features a single diode mounted on a small PCB, making it easy to integrate into circuits. The diode allows current to flow in only one direction causing it to emit light that is used as an indicator, for lighting, or as part of displays in electronic circuits. Its simple design and clearly labeled pins allow for easy use.
In this project it will be used for visual cues during the sorting process.

## Button
![Microcontroller](https://github.com/lukavidic/ColorSorter_B/blob/project/images/HS-KEY1B%20key%20switch%20module.png)

The HS_KEY1B is a compact single-button module designed for STEM projects and DIY electronics. It features a tactile push button for user interaction, mounted on a small PCB for easy integration into circuits. The module includes labeled pins for straightforward wiring and compatibility with microcontrollers. Its lightweight and durable design make it suitable for prototyping and educational applications. Ideal for input tasks, it can be used in projects like user interfaces, signal triggers, or button-controlled operations.

## Battery Case
Used to power the system components.

# Missing Components
The following components are required to complete the system:

- **Color Sensor**: A color sensor is required to accurately detect the colors of the tiles to be sorted.
  
- **Wi-Fi Module**: If the selected microcontroller does not come with integrated Wi-Fi capabilities, an external Wi-Fi module will be required to establish communication between the device and the PC application.
- **MIC5365 SC70-5 package**

# Power Supply Analysis

Power requirements could be met using three 1.5V batteries connected in series. This configuration provides a total voltage of 4.5V, which is sufficient to power the servo motor in our setup.
However, since the microcontroller operates at 3.3V, directly supplying it with 4.5V could damage it. To prevent this, we opted for a Low Dropout (LDO) regulator, specifically the MIC5365 in the SC70-5 package.
The MIC5365 was chosen due to its:
- Input voltage range of 2.5V to 5V, which perfectly accommodates the 4.5V provided by our battery pack.
- Fixed output voltage of 3.3V, ensuring a safe and stable power supply for the microcontroller.
- Low dropout voltage (~50mV at 150mA), allowing it to maintain a steady output even as the battery voltage drops over time.
- Compact size, minimizing the space required on our PCB.