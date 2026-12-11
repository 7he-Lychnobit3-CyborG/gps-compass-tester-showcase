# GPS + Compass Tester

A portable bench and field tester for **drone** navigation sensors: it checks a drone's GPS receiver and magnetic compass in one glance.

![GPS + Compass Tester running on the field unit](2-field-unit-closeup.jpg)

*Tester software running on the built hardware unit.*

## About the project

Before a GPS module or compass goes on a drone, or when a drone's navigation misbehaves, it needs a quick, trustworthy check. This tester is built for drone builders and maintenance crews. This tool reads both sensors over serial, decodes the live data and shows whether each one is healthy, with the raw data underneath for anyone who wants to dig in. It runs on a small touchscreen mounted in a rugged carry case, so it can be used on the bench or out in the field.

## Features

• **Connection status:** one banner shows whether the GPS and the compass are connected or linked.<br>
• **Satellite counts:** satellites visible and satellites locked, updated live.<br>
• **HDOP:** a direct read of the fix quality.<br>
• **Fix status:** clear NO FIX or LOCKED indication.<br>
• **Date and time:** taken from the GPS and shown in IST.<br>
• **Compass heading:** heading in degrees with a plain-language direction and a working or fault state.<br>
• **Raw data panels:** the live NMEA sentences from the GPS and the X / Y / Z readings from the compass.<br>
• **Tactical dark UI:** high-contrast colours that stay readable outdoors, with large values and a single exit button.

## Screenshots

### Software interface
Shown here with no satellite fix indoors.

![Software interface](1-software-ui.png)

### Field unit
Locked on 11 satellites with the compass reading a heading.

![Field unit in its case](3-field-unit.jpg)

## Hardware

• Drone-grade GPS module and magnetic compass module (the same type used on drone flight controllers).<br>
• Touchscreen display in a rugged carry case.<br>
• Panel power switches, status LED, and a voltage and current meter.<br>
• Test leads for powering the unit and the device under test.

## Technology

Python with a Tkinter graphical interface, reading NMEA data from the GPS and raw magnetometer data from the compass over serial.

## Source code

The source code is private. A demonstration is available on request.

## Author

Designed and developed by **Subhamoy Paul**<br>
GitHub: [7he-Lychnobit3-CyborG](https://github.com/7he-Lychnobit3-CyborG)

Copyright (c) 2026 Subhamoy Paul. All rights reserved.

## Contact

📞 **Phone:** +91 72783 18398<br>
📧 **Email:** [subhamoy.paul7278318398@gmail.com](mailto:subhamoy.paul7278318398@gmail.com)<br>
💼 **LinkedIn:** [Subhamoy Paul](https://www.linkedin.com/in/subhamoy-paul-b65179294)

#gps #compass #drone #robotics #makeinindia
