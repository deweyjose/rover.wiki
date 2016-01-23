This is a simple project to see if I could get a rover to autonomously rover about the kitchen without doing too much damage.

# Parts

Raspberry Pi Model B
https://www.raspberrypi.org/products/model-b/

Ultrasonic Range Finder (part of a sunfounder sensor kit)

RoboClaw 2/7A Motor Controller 
https://www.pololu.com/product/2399

Whippersnapper Runt Rover Kit 
https://www.servocity.com/html/whippersnapper_runt_rovertm__6.html#.Vo8R_pMrJp8

RAVPower Portable Charger 6700mAh External Battery Pack (2.4A Output, 2A Input, iSmart Technology) - Blue 

Griffin Technology GC17097 USB Mini-Cable Kit

4AA Amazon Basic rechargable batteries
EBL 8 Bay AA, AAA, Ni-MH, Ni-Cd Rechargeable Battery Charger

4 Cell Flat Battery Tray
4 Cell Flat Battery Tray ABS Mount for Runt Rovers
https://www.servocity.com/html/4_cell_battery_trays.html#.Vo8SIJMrJp8

Mount for 2x5A Roboclaw Controller
https://www.servocity.com/html/roboclaw_controller_mounts.html#.Vo8TNZMrJp8

8 .3125 in L x 6-32 Zinc-Plated Alloy Steel Socket Head Cap Screw (25 pk)
https://www.servocity.com/html/6-32_socket_head_machine_screw.html

6-32 Nylock Nuts (25 pack)
https://www.servocity.com/html/6-32_nylock_nuts_pack__632142_.html

8 Aluminum Hub Spacer (1/8 in. thick)
https://www.servocity.com/html/hub_spacers.html#.Vo8TrZMrJp8

# Code:

Initially I started this project using the WiringPi GPIO interface library for the Raspberry Pi. Instructions on how to download and install the library on the RPi can be found here http://wiringpi.com/download-and-install/.

I found it pretty painful coding on the RPi itself. So I started using a remote development setup using Netbeans. This tutorial is helpful https://netbeans.org/kb/docs/cnd/remotedev-tutorial.html.

wiringPi was fun but I fell back to Python and the libraries published by the manufacturer of the motor controller (Ion Motion).

The most convenient IDE I've found so far is Komodo while working with Python. It's remote debugging setup has been the most straight forward. It's a commercial product with a 21-day fully featured license. We'll see if I pay up...

You need to run this on the RPi:
pip install komodo-python-dbgp

# Useful Links:

Make SSH access not terrible on the RPi
https://www.andreagrandi.it/2014/09/02/how-to-configure-edimax-ew-7811un-wifi-dongle-on-raspbian/

Reconfigure UART for use with motor controller
https://sites.google.com/site/semilleroadt/raspberry-pi-tutorials/gpio