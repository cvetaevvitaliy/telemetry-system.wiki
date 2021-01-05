## Ground station (RX)

This is a module that includes one PCB:

- LoRa transceiver (E19-868M30S)  - 1W power output
- MCU STM32F405
- OLED display
- Lipo charging chip
- Data loger - logging of received information to MicroSD


#### Block diagram

![](https://github.com/cvetaevvitaliy/telemetry-system/blob/master/doc/pic/Ground-station.png)


The display is only needed to display service information, all telemetry is transmitted to a PC via USB to display telemetry in a GUI application, transmission of control commands for the "air device"

![](https://github.com/cvetaevvitaliy/telemetry-system/blob/main/doc/pic/Ground_station.png)


[Download schematic](https://github.com/cvetaevvitaliy/telemetry-system/blob/main/doc/HW/Ground_station_RX.pdf) 