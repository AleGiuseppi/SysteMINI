# SysteMINI

This repository contains a collection of simple control systems designed for teaching and demonstrating key concepts of control engineering and automation. 

Each of such systems is a **SysteMINO**: a prototype that fits on a desk, simple to print, wire and program, typically paired with a digital twin that runs on a PC. All systems were designed and built by Alessandro Giuseppi for the classroom demos of the courses ["Automazione"](https://sites.google.com/diag.uniroma1.it/alessandro-giuseppi/teaching/automazione) (automation), ["Laboratorio di Automatica"](https://sites.google.com/diag.uniroma1.it/alessandro-giuseppi/teaching/laboratorio-di-automatica) (automatic control lab) and ["Intelligent and Hybrid Control"](https://sites.google.com/diag.uniroma1.it/alessandro-giuseppi/teaching/IHC) that he teaches at Sapienza University of Rome.

Every SysteMINO was designed to be:
- cost effective, preferring common components over superior, but niche, ones
- simple to wire, requiring little or no soldering and thus preferring off-the-shelf integrated circuits over custom ones
- trivial to 3D print, using mostly PLA with no supports
- modular, relegating advanced functions to addons and optional parts to print

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SysteMINO&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description | Purpose |
|:---:|---|---|
| [**Hoverino**](https://github.com/AleGiuseppi/Hoverino)<br><a href="https://github.com/AleGiuseppi/Hoverino"><img src="images/hoverino.jpg" width="170" alt="Render of Hoverino"></a> | Air levitator: a ball in a vertical tube, held up by the air of a blower and controlled by an Arduino Uno. | Used to demonstrate PID control on a real plant: what each term does, sensor faults, and a digital twin on the PC. |
| **Misurino**<br>*TBC*<br><img src="images/misurino.jpg" width="150" alt="Photo of the Misurino prototype: an ultrasonic sensor on a servo, in a red printed mount on an Arduino"> | An ultrasonic distance sensor on a servo, sweeping like a sonar, paired with an IMU. | Sensors, measurement and signal conditioning: noise, outliers, and moving-average, exponential and median filters. |
| **Frequenzino**<br>*TBC*<br><img src="images/frequenzino.jpg" width="170" alt="Photo of the Frequenzino prototype: a pocket oscilloscope showing a sine wave next to the signal generator on a breadboard"> | A frequency-response analyser on an Arduino Nano ESP32: a signal generator sweeps the frequency, the board measures input and output of a small circuit (RC, RLC, active filters). | Bode diagrams measured on a real circuit and laid over the theoretical ones; gain, phase and resonance. |
| **Motorino**<br>*TBC*<br><img src="images/motorino.jpg" width="170" alt="Photo of the Motorino prototype: a gear motor turning an arm, an ESP32-S3 and three knobs on a red printed plate"> | DC gear motor with an encoder turning an arm, controlled by an ESP32-S3, with knobs to set the gains. | Speed and position control: from ON/OFF to PID step by step, and relay auto-tuning with Ziegler-Nichols. |
| [**Guitarina**](https://github.com/AleGiuseppi/Guitarina)<br>*TBC*<br><a href="https://github.com/AleGiuseppi/Guitarina"><img src="images/guitarina.jpg" width="170" alt="Render of Guitarina"></a> | Four strings on a printed frame, each tuned by a gear motor and plucked by a servo, heard through a pickup by an ESP32-S3. | Guitar tuning as feedback control: the note heard is the measurement, the angle of the motor is the control input. Simple melodies can be played combining scheduling optimization and control theory. |
| **Dondolino**<br>*TBC*<br><img src="images/dondolino.jpg" width="150" alt="Render of the Dondolino concept: a double pendulum on a dark panel"> | Double pendulum: the first link driven by a motor, an encoder at the elbow and a camera looking at it. | Nonlinear and chaotic dynamics, and models learnt from data (SINDy, DMD) on a real plant. |
| **Flexino**<br>*TBC*<br><img src="images/flexino.jpg" width="170" alt="Render of the Flexino concept: a steel rule clamped on edge on the hub of a motor, with white markers along it"> | Flexible beam: a steel rule clamped on edge on the hub of a motor, with a camera above that follows white markers along it. | Vibrations of a flexible structure: lightly damped modes, input shaping, and models learnt from video (DMD, SINDy). |
| **Ladderino**<br>*TBC*<br><img src="images/ladderino.jpg" width="170" alt="Render of the Ladderino concept: a red printed base with an operator panel, and a sloping ramp where light and dark marbles are sorted into a bin"> | Marble sorting cell: light and dark marbles roll down a ramp, a sensor reads their colour, and two solenoids release them one at a time and send each to its side of a bin. An ESP32-S3 running OpenPLC controls it, with an operator panel of buttons, lamps and an emergency stop. | Logic control with a PLC: ladder diagrams, timers and counters, sequences as state machines, interlocks and the emergency stop, on a small machine that can jam and miscount. |
| [**PIDgeon**](https://github.com/AleGiuseppi/PIDgeon)<br><a href="https://github.com/AleGiuseppi/PIDgeon"><img src="images/pidgeon.svg" width="110" alt="The pigeon of PIDgeon"></a> | Software demonstrator of a simulated drone, and an oven, under PID control. | PID tuning step by step, in twelve guided lessons: windup, noise, disturbances, feed-forward, Ziegler-Nichols. A companion [web page](https://alegiuseppi.github.io/pidgeon-web/) lets the students try the tuning. |



## How each one is organised

The typical SysteMINO has the following structure.

```
Hoverino/
├── README.md                  what the SysteMINO is
├── LICENSE
├── hardware/
│   ├── README.md              how it is built
│   ├── bill-of-materials.md   what to buy
│   ├── stl/                   the parts to print
│   └── renders/               pictures of the assembled prototype
└── software/
    ├── README.md              where to start
    ├── firmware/              what to load on the board
    └── digital-twin/          the PC program, with the simulated SysteMINO
```

## List of systems designed by students over the years

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Photo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Description |
|:---:|---|---|
| <a href="https://github.com/GiovaGG/haptic-paddle-teleoperation-"><img src="images/haptic-paddle.jpg" width="110" alt="Photo of the haptic paddle: a blue printed paddle moved by hand, with the ultrasonic sensor of the slave arm in front of it"></a> | [**Haptic paddle teleoperation**](https://github.com/GiovaGG/haptic-paddle-teleoperation-)<br>Giovanni Gentiloni Silveri | A low-cost haptic paddle, driven by a DC motor, that teleoperates a LEGO arm moved by a servo. An ultrasonic sensor on the arm measures the distance from an obstacle, and the paddle resists more and more as the arm gets closer. Controlled by an Arduino Uno programmed from Simulink. |
| <a href="https://github.com/MatteoP04ita/Levitatore"><img src="images/levitatore.jpg" width="110" alt="Photo of Levitatore: a transparent vertical tube with a red cap, on a transparent box with the electronics"></a> | [**Levitatore**](https://github.com/MatteoP04ita/Levitatore)<br>Matteo Proietti | Air levitator: a table-tennis ball in a vertical tube, held up by the air of a blower and controlled by an Arduino Uno through a laser distance sensor. |
| <a href="https://github.com/carlottasantostefano/Quadruped-Robot-SLAM"><img src="images/quadruped-robot-slam.jpg" width="220" alt="Illustration of the quadruped robot: a four-legged kit with a distance sensor on a rotating servo, sweeping a fan of rays over 180 degrees"></a> | [**Quadruped robot SLAM**](https://github.com/carlottasantostefano/Quadruped-Robot-SLAM)<br>Carlotta Santostefano<br>Valeria Negru | A low-cost four-legged robot that estimates where it is and maps an unknown room without a LiDAR: a time-of-flight distance sensor on a servo sweeps 180° in 21 measurements, and MATLAB on a PC, linked over Wi-Fi, matches each scan to an occupancy grid. Built on a Freenove kit with an Arduino Mega 2560, and tested both in Simulink and on the real robot. |

## Related systems

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Photo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Description |
|:---:|---|---|
| <a href="https://apmonitor.com/heat.htm"><img src="https://apmonitor.com/pdc/uploads/Main/tclab_transparent.png" width="150" alt="Photo of the TCLab: a blue shield with two transistors as heaters, plugged on an Arduino"></a> | [**TCLab**](https://apmonitor.com/heat.htm)<br>John Hedengren, Brigham Young University | Temperature Control Lab: an Arduino shield with two heaters and two temperature sensors, driven from Python, MATLAB or Simulink. A slow thermal plant, safe on any desk, for identification, PID and model predictive control. |
| <a href="https://www.ba-bot.com"><img src="https://ba-bot.com/cdn/shop/files/ad_1_b.jpg?width=400" width="110" alt="Photo of BaBot: a hand drops an orange ball on a small plate held by three servo-driven legs"></a> | [**BaBot**](https://www.ba-bot.com)<br>Johan Link<br>[JohanLink/BABOT](https://github.com/JohanLink/BABOT) | Ball-balancing robot: three servo-driven arms tilt a plate to keep a ball still on it, while an array of infrared sensors under the plate tracks the ball. Sold as a kit, with code and 3D models freely available. |


## Licence

© 2026 Alessandro Giuseppi. Every SysteMINO, and this index, is released under the [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE) licence (CC BY-NC 4.0).

- **Allowed:** using, building, changing and sharing them for research, teaching and personal use, giving credit: «SysteMINI, Alessandro Giuseppi», with a link to the repository.
- **Not allowed:** commercial use. For that, contact the author.

## Acknowledgements

This work was partially funded and supported by [Automation Intelligence and Control](https://www.ai-co.eu) (AI-CO), a startup of Sapienza University of Rome.
