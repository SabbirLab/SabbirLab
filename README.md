<div align="center"><a href="https://sabbirlab.github.io/portfolio/"><img src="https://sabbirlab.github.io/portfolio/assets/portrait.jpg" width="112" alt="Sabbir Ahmed"></a>
Sabbir Ahmed
Electrical & Electronic Engineering · United International University, Bangladesh

Wireless sensor networks · Rover electronics · Digital design

Portfolio　·　Interactive lab　·　LinkedIn　·　Email
</div>What I build
I’m a third-year EEE undergraduate at UIU. I work on the link between a physical device and the data it produces. For my Wi-Fi coverage project, I used an ESP32 to measure signal strength at different locations, then mapped those readings in MATLAB to find weak spots.

At CENTeR, UIU’s Center for Emerging Networks and Technologies Research, I use CupCarbon to model wireless sensor networks. I move nodes around a simulated environment to explore which devices can communicate and where links may drop out.

Open to research collaborations and internships in embedded systems, IoT, power electronics and VLSI. Get in touch on LinkedIn.
Rover electronics
As a member of the UIU Mars Rover Team’s electrical sub-team in 2024–2025, I helped integrate and test electronics, worked on microsoldering and rover simulations, and documented the competition setup. I worked with Arduino, ESP32, Teensy and STM32 boards.
2025 competition	Team result
University Rover Challenge	6th worldwide and 100/100 on the science task. UIU also recognized the team as Best Asian Team.
Anatolian Rover Challenge	3rd overall, with recognition for autonomous driving and control, and science.
Try the engineering
<table>
<tr>
<td width="50%" valign="top">Wi-Fi coverage mapping
ESP32 · MATLAB · RSSI

I paired each received signal strength reading with its measurement position. MATLAB interpolates between those points to estimate coverage. The boundary between strong and weak coverage is where I’d take the next measurement.

View the coverage map
</td>
<td width="50%" valign="top">Sequential tail lights
Verilog · Cadence · Icarus Verilog

Hasan Rayhan Rabbe and I designed a seven-state Moore controller. Our self-checking testbench passed 12 of 12 checks. When both inputs are active at idle, the left signal takes priority.

View the timing diagram
</td>
</tr>
</table>
Open the interactive lab to move a virtual router, switch a CMOS NAND gate, step through the turn signals, compare transformer readings or explore solar inverter clipping.
More projects
Project	What I built or tested
Voice matching in MATLAB	A recording interface that displays FFT spectra and compares speech samples using normalized cross-correlation.
100 VA step-down transformer	Our team wound and tested a 220 V / 22 V transformer. The secondary dropped from 22 V at no load to 20 V at rated load, giving 10% voltage regulation.
Residential electrical design	Electrical planning and load calculations for a six-storey residential building.
Smart bus alert	An ESP32 proximity alert using an HC-SR04 ultrasonic sensor, LCD and Bluetooth.
Joystick-controlled car	Wireless control using an analog joystick and ESP-NOW.
<details>
<summary><strong>More circuits and code</strong></summary>- 2 × 3 matrix keypad — Scan rows and columns on an ESP32 and report keypresses over serial.
- Series RLC resonance — Sweep capacitance from 0.1 to 20 µF in MATLAB at a fixed 1 kHz input.
- Four-way traffic lights — Sequence traffic lights with a 555 timer and a CD4017 counter.
Browse all public repositories
</details>Research questions
- Wireless sensing: How well do simulated links predict the weak spots in a measured Wi-Fi coverage map?
- Biosignals: Can an EMG controller recognize the same movement across different users and recording sessions?
- VLSI: How do analog front ends and digital logic work together to turn a sensor signal into usable data?
- Vehicle-to-grid power: How do dual active bridge (DAB) and CLLC converters compare for bidirectional charging, and how could V2X communication coordinate it?
Tools I use
Area	Tools and methods
Embedded systems	C, C++, Arduino, ESP32, ESP-NOW, Wi-Fi, Bluetooth
Hardware	Teensy, STM32, microsoldering, analog circuits, transformer construction and testing
Modeling and analysis	MATLAB, Simulink, Python, CupCarbon, numerical methods, DSP
Digital logic	Verilog, Cadence, Icarus Verilog, finite state machines, testbenches
Documentation	Git, GitHub, LaTeX
Currently exploring VLSI design flows, PLECS, STM32G4, TI C2000 and connected-vehicle simulation with SUMO, OMNeT++ and Veins.
Education
United International University
B.Sc. in Electrical and Electronic Engineering, in progress

Gopalganj Polytechnic Institute
Diploma in Electrical Technology, CGPA 3.77/4.00
<div align="center">Have a project in mind? Tell me what you’re building and what you want to test.

LinkedIn · sahmedeee7@gmail.com · Instagram · X
</div>
