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
  
## LED Light
Used for status indication or visual cues during the sorting process. Its specific role will depend on the system's final design.

## Button
Currently available for use as a physical control (e.g. for starting/stopping the sorting process). However, additional buttons may be required for other functionalities.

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