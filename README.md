# Mobile robot hardware platform

## Project Description

Modulated IR sensor which can be used for object detection from low distance (several centimeters). Module contains 4 sensors and 6 IR LED. It can be used in a sumo robot.

The module uses an external clock to generate a square-wave signal through an IR LED. The peak detection circuit forwards the analog value either to the output (using specific jumpers) or to the comparator input. Additional LED can give information about current sensor status.s

## Main functionality

- 4x channels
- possibility of usage as analog or digital sensor
- signal LED
- IDC connector
- additional 4x comparator channels for other analog sensors (for example not modulated IR line detection sensor)

## Requirements

- input power line 5V (supply) and 3V3 (signal)
- input clock line (tested with 1kHz square signal)

## Recommended usage

It is recommended to use the sensor with [mobile robot hardware platform](https://github.com/Bartosz-Woj/Mobile_robot_hardware_platform_STM32). The module can be connected via IDC wire or mounted board-on-board as on the photos.

## Photos

- **Main module schematic:**  
  ![PCB top side](./photos/main_schematic.png)
- **Modulated circuit schematic:**  
  ![PCB top side](./photos/modulated_IR_circuit.png)
- **Comparator circuit schematic:**  
  ![PCB top side](./photos/comparator_circuit.png)
- **PCB:**
  - PCB ![PCB](./photos/PCB.png)
  - PCB photo ![PCB photo](./photos/PCB_photo.jpg)
  - PCB photo with 3d printed cover ![PCB photo with 3d printed cover](./photos/PCB_with_cover.jpg)
- **Assembly:**  
   ![PCB top side](./photos/sensor_on_robot_hardware_platform1.jpg)

---

## Project status

Finished

## Author

- **Project by:** Bartosz-Woj (Bartosz Wojciechowski)
- **Date:** 10.11.2025

---

## License

Licensed under the **CERN Open Hardware License v2 – Permissive (CERN-OHL-P)**  
You are free to **use, modify, and redistribute** this project, provided that you **credit the original author**.

---
