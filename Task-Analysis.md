# Task Analysis

## Overview
This section provides a detailed breakdown of the primary tasks required for the successful implementation of the **Color_Sorter** project. Each task is analyzed to identify its functional and technical requirements.

## Task 1: Sorting tiles by color
- The system must accurately detect the color of each tile.  
- Tiles will be sorted into separate boxes based on their detected color.  
- **Key Considerations**:
  - Selection of appropriate color sensors.
  - Ensuring precise and reliable detection.
  - Mechanical design for moving and sorting tiles efficiently.

## Task 2: PC application with Wi-Fi communication
- A PC application will enable real-time monitoring and control of the sorting process.  
- The application must:  
  - Display the tile sorting process dynamically.
  - Provide controls for starting, stopping, and configuring the device.  
  - Establish communication with the device over Wi-Fi.  
- **Key Considerations**:
  - Choosing a suitable protocol for Wi-Fi communication.
  - Designing an intuitive user interface for easy operation.

## Task 3: Command-based device management (physical control)

- The device will feature physical controls, allowing users to directly manage the system without relying on the PC application or Wi-Fi communication, through physical buttons.
- **Physical Controls**:  
  - Buttons for starting and stopping the sorting process.  
  - A reset button to restart the system when it is required.
- **Implementation**:  
  - The physical controls will be connected to the microcontroller, which will continuously monitor their states.  
  - Upon receiving a command, the microcontroller will execute predefined actions.
- **Key Considerations**:
  - Reliable detection of button presses.
