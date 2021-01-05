## Transmitting module (TX)

This is a module that includes separate PCB modules for scalability:

- GPS module and SMA connectors 
- MCU module: LoRa transceiver (E19-868M30S)  - 1W power output, MCU STM32F405, logging data to MicroSD card (black box)
- IMU module ( acc, gyro, pressure, sensor )
- Servo module - to control flight stabilization (MCU STM32F405)
- Power module - for power supply of all modules

#### Block diagram

![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/Telemetry-module-RX.png)

[Download schematic MCU module](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/HW/Ground_station_RX.pdf) <br>
[Download schematic Servo module](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/HW/Telemetry_module_TX_SERVO.pdf) <br>
[Download schematic Power module](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/HW/Telemetry_module_TX_Power.pdf) <br>

<br>
<br>



![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/TX.png)

<br>
<br>

### Full assembly 
![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/TX_assem.png)

<br>
<br>

### GPS module
![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/GPS_module_2.png)

<br>
<br>

### MCU module
![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/MCU_module_T.png)

<br>
<br>


![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/MCU_module_B.png)

<br>
<br>

### Servo module
![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/SERVO_module_T.png)

<br>
<br>


![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/SERVO_module_B.png)

<br>
<br>

### Power module
![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/POWER_module_T.png)

<br>
<br>


![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/POWER_module_B.png)