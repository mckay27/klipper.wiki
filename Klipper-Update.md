How to update Klipper on Main board and Toolhead board.

Both boards have Katapult bootloader installed

# Main Board
Ensure klipper service is stopped `sudo service klipper stop`\
From Klipper directory (`~/klipper`)\
`make menuconfig

Use following options
- Micro-controller Architecture (STMicroelectronics STM32)
- Processor Model (STM32H723)
- Bootloader offset (128KiB bootlader)
- Clock Reference (25 MHz crystal)
- Communication interface (USB to CAN bus bridge (USB on PA11/PA12))
- CAN bus interface (CAN bus (on PD0/PD1))
- (1000000) CAN bus speed

[Reference](https://canbus.esoterical.online/mainboard_flashing/common_hardware/BigTreeTech%20Manta%20M8P%20v2.0/README.html)

`make`

[Esoterical Guide](https://canbus.esoterical.online/mainboard_flashing)

# Toolhead
Ensure klipper service is stopped `sudo service klipper stop`\
From Klipper directory (`~/klipper`)\
`make menuconfig`

Use following options
- Micro-controller Architecture (Raspberry Pi RP2040/RP235x)
- Processor model (rp2040)
- Bootloader offset (16KiB bootloader)
- Communication interface (CAN bus)
    - (4) CAN RX gpio number
    - (5) CAN TX gpio number
    - (1000000) CAN bus speed

[Reference](https://canbus.esoterical.online/toolhead_flashing/common_hardware/BigTreeTech%20SB2209%20(RP2040)/README.html)

`make`

[Esoterical Guide](https://canbus.esoterical.online/toolhead_flashing.html)

# Flashing to board
From Katapult scripts directory (`~/katapult/scripts`)\
Get toolhead board UUID from printer.cfg\
Upload FW `python3 flashtool.py -i can0 -f ~/klipper/out/klipper.bin -u *UUID*`
