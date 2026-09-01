How to update Klipper on Main board and Toolhead board.

Both boards have Katapult bootloader installed

# Main Board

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

`make`

From Katapult scripts directory (`~/katapult/scripts`)\
Get toolhead board UUID from printer.cfg\
Upload FW `python3 flash_can.py -i can0 -f ~/klipper/out/klipper.bin -u *UUID*`

[Esoteric Guide](https://canbus.esoterical.online/toolhead_flashing.html)