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

# Key Design Considerations
- **Power Requirements**: Sizing the battery pack to provide adequate power for all components, considering their voltage and current needs.