![Sabbir Ahmed • Electrical engineering](./cover.svg)

<div align="center">

**Electrical & Electronic Engineering · United International University, Bangladesh**

Wireless sensor networks · Rover electronics · Digital design

[**Portfolio**](https://sabbirlab.github.io/portfolio/)　·　[**Interactive lab**](https://sabbirlab.github.io/portfolio/#lab)　·　[**LinkedIn**](https://www.linkedin.com/in/sabbirahmed360/)　·　[**Email**](mailto:sahmedeee7@gmail.com)

</div>

## From the lab

I’m a third-year EEE undergraduate at UIU. For my [Wi-Fi coverage project](https://sabbirlab.github.io/portfolio/#wifi), I used an ESP32 to measure signal strength at different locations, then mapped those readings in MATLAB to find weak spots.

At **CENTeR**, UIU’s Center for Emerging Networks and Technologies Research, I use CupCarbon to model wireless sensor networks. I move nodes around a simulated environment to explore which devices can communicate and where links may drop out.

**Open to research collaborations and internships** in embedded systems, IoT, power electronics and VLSI. [Get in touch on LinkedIn](https://www.linkedin.com/in/sabbirahmed360/).

## Rover electronics

As a member of the [UIU Mars Rover Team’s electrical sub-team](https://sabbirlab.github.io/portfolio/#rover) in 2024–2025, I helped integrate and test electronics, worked on microsoldering and rover simulations, and documented the competition setup. I worked with Arduino, ESP32, Teensy and STM32 boards.

| 2025 competition | Team result |
| :--- | :--- |
| [University Rover Challenge](https://www.marsrover.uiu.ac.bd/achievements/achievements.html) | **6th worldwide** and **100/100** on the science task. UIU also recognized the team as [Best Asian Team](https://www.uiu.ac.bd/event/meet-the-champions-of-uiua-celebration-of-excellence-resilience-and-inspiration/). |
| [Anatolian Rover Challenge](https://sabbirlab.github.io/portfolio/#experience) | **3rd overall**, with recognition for autonomous driving and control, and science. |

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [Wi-Fi coverage mapping](https://sabbirlab.github.io/portfolio/#wifi)

**ESP32 · MATLAB · RSSI**

I paired each received signal strength reading with its measurement position. MATLAB interpolates between those points to estimate coverage. The boundary between strong and weak coverage is where I’d take the next measurement.

[![Wi-Fi signal map](https://sabbirlab.github.io/portfolio/assets/project-wifi.jpg)](https://sabbirlab.github.io/portfolio/#wifi)

[View the coverage map](https://sabbirlab.github.io/portfolio/assets/project-wifi.jpg)

</td>
<td width="50%" valign="top">

### [Sequential tail lights](https://github.com/SabbirLab/ford-thunderbird-sequential-taillight-fsm)

**Verilog · Cadence · Icarus Verilog**

Hasan Rayhan Rabbe and I designed a seven-state Moore controller. Our self-checking testbench passed **12 of 12 checks**. When both inputs are active at idle, the left signal takes priority.

[![Simulated lamp sequence](https://sabbirlab.github.io/portfolio/waveform.png)](https://github.com/SabbirLab/ford-thunderbird-sequential-taillight-fsm)

[View the timing diagram](https://sabbirlab.github.io/portfolio/waveform.png)

</td>
</tr>
</table>

**[Open the interactive lab](https://sabbirlab.github.io/portfolio/#lab)** to move a virtual router, switch a CMOS NAND gate, step through the turn signals, compare transformer readings or explore solar inverter clipping.

## Project directory

| Project | What I built or tested |
| :--- | :--- |
| [Voice matching in MATLAB](https://github.com/SabbirLab/dsp-voice-authentication) | A recording interface that displays FFT spectra and compares speech samples using normalized cross-correlation. |
| [100 VA step-down transformer](https://github.com/SabbirLab/Design-and-Construction-of-a-100-VA-Single-Phase-Step-Down-Transformer-220V-22V-) | Our team wound and tested a 220 V / 22 V transformer. The secondary dropped from 22 V at no load to 20 V at rated load, giving **10% voltage regulation**. |
| [Residential electrical design](https://github.com/SabbirLab/multi-storey-building-electrical-design) | Electrical planning and load calculations for a six-storey residential building. |
| [Smart bus alert](https://github.com/SabbirLab/ESP32_Bus_Alert_System-SmartBusNotifier-) | An ESP32 proximity alert using an HC-SR04 ultrasonic sensor, LCD and Bluetooth. |
| [Joystick-controlled car](https://github.com/SabbirLab/Sabbir-Ahmed) | Wireless control using an analog joystick and ESP-NOW. |
| [Bluetooth soccer robot](https://github.com/SabbirLab/Soccerbot-by-using-Esp32) | Character commands control steering and speed on an ESP32. |
| [Selective image blur](https://github.com/SabbirLab/Sketch-and-Blur-Projects-By-Using-Matlab) | A freehand mask preserves the subject while a Gaussian filter softens the background. |
| [University records in C](https://github.com/SabbirLab/My_SPL_course_work-C-programming-based-project-work-) | A console application for enrollment, grading and transcripts. |

<details>
<summary><strong>More circuits and code</strong></summary>

- [2 × 3 matrix keypad](https://github.com/SabbirLab/2x3-Keypad-Using-ESP32) — Scan rows and columns on an ESP32 and report keypresses over serial.
- [Series RLC resonance](https://github.com/SabbirLab/Sabbir) — Sweep capacitance from 0.1 to 20 µF in Multisim at a fixed 1 kHz input.
- [Four-way traffic lights](https://github.com/SabbirLab/Four-Way-Traffic-Light-Control-Using-555-Timer-CD4017) — Sequence traffic lights with a 555 timer and a CD4017 counter.

[Browse all public repositories](https://github.com/SabbirLab?tab=repositories)

- [MATLAB exercises](https://github.com/SabbirLab/Matlab-work-01) — Compare sinusoidal signals and inspect phase in an RL circuit.

</details>

## Research questions

- **Wireless sensing:** How well do simulated links predict the weak spots in a measured Wi-Fi coverage map?
- **Biosignals:** Can an EMG controller recognize the same movement across different users and recording sessions?
- **VLSI:** How do analog front ends and digital logic work together to turn a sensor signal into usable data?
- **Vehicle-to-grid power:** How do dual active bridge (DAB) and CLLC converters compare for bidirectional charging, and how could V2X communication coordinate it?

## Tools I use

| Area | Tools and methods |
| :--- | :--- |
| Embedded systems | C, C++, Arduino, ESP32, ESP-NOW, Wi-Fi, Bluetooth |
| Hardware | Teensy, STM32, microsoldering, analog circuits, transformer construction and testing |
| Modeling and analysis | MATLAB, Simulink, Python, CupCarbon, numerical methods, DSP |
| Digital logic | Verilog, Cadence, Icarus Verilog, finite state machines, testbenches |
| Documentation | Git, GitHub, LaTeX |

**Currently exploring** VLSI design flows, PLECS, STM32G4, TI C2000 and connected-vehicle simulation with SUMO, OMNeT++ and Veins.

## Education

**United International University**  
B.Sc. in Electrical and Electronic Engineering, in progress

**Gopalganj Polytechnic Institute**  
Diploma in Electrical Technology, CGPA **3.77/4.00**

---

<div align="center">

**Have a project in mind?** Tell me what you’re building and what you want to test.

[LinkedIn](https://www.linkedin.com/in/sabbirahmed360/) · [sahmedeee7@gmail.com](mailto:sahmedeee7@gmail.com) · [Instagram](https://www.instagram.com/yes_sabbir/) · [X](https://x.com/yes_sabbir)

</div>
