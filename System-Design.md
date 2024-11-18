# System Design

## Overview
This section provides an overview of the components used in the **Color_Sorter** project. It includes the components currently available, those needed for system functionality, and the missing components that must be sourced.

## Available Components
The following components are currently available for use:

- **Servo Motor**: The servo motor is responsible for moving the tiles into separate boxes after they have been sorted by color. It is an essential part of the mechanical sorting process.
  - Tiny and lightweight with high output power. Servo can rotate approximately 180 degrees (90 in each direction).
    Operating voltage: 4.8 V (~5V)
    The operation of the servo motor is controlled by a PWM signal generated from the control board.
    The frequency of this PWM signal is 50Hz(20ms), and the rotation angle depends on the pulse width (duty cycle) of the signal.
     - 1 ms corresponds to the leftmost position (-90°)
     - 1.5 ms corresponds to the middle position (0°)
     - 2 ms corresponds to the rightmost position (+90°).
  - **Datasheet**:        
https://robojax.com/learn/arduino/robojax-servo-sg90_datasheet.pdf?srsltid=AfmBOopD3Z5hOGWZ4VmRCwuKo6EJWqkDy6822h03Ap6qJvSnyEgBYcsb
    

- **Infrared Sensor**: Initially available, but not suitable for this project. The infrared sensor cannot be used for color detection, so it needs to be replaced with a color sensor.
  
- **LED Light**: Used for status indication or visual cues during the sorting process. Its specific role will depend on the system's final design.

- **Button**: Currently available for use as a physical control (e.g. for starting/stopping the sorting process). However, additional buttons may be required for other functionalities.

- **Battery Case**: Used to power the system components.

## Missing Components
The following components are required to complete the system:

- **Microcontroller**: The microcontroller is essential for controlling the system and processing inputs from sensors, buttons, and Wi-Fi communication.

- **Color Sensor**: A color sensor is required to accurately detect the colors of the tiles to be sorted.
  
- **Wi-Fi Module**: If the selected microcontroller does not come with integrated Wi-Fi capabilities, an external Wi-Fi module will be required to establish communication between the device and the PC application.
  
- **Additional Button**: Reset mechanism for the microcontroller.

## Key Design Considerations
- **Power Requirements**: Sizing the battery pack to provide adequate power for all components, considering their voltage and current needs.