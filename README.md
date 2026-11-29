# SysteMINI

This repository contains a collection of simple control systems designed for teaching and demonstrating key concepts of control engineering and automation. 

Each of such systems is a **SysteMINO**: a prototype that fits on a desk, simple to print, wire and program, typically paired with a digital twin that runs on a PC. All systems were designed and built by Alessandro Giuseppi for the classroom demos of the courses "Automazione" (automation), "Laboratorio di Automatica" (automatic control lab) and "Intelligent and Hybrid Control" that he teaches at Sapienza University of Rome.

Every SysteMINO was designed to be:
- cost effective, preferring common components over superior, but niche, ones
- simple to wire, requiring little or no soldering and thus preferring off-the-shelf integrated circuits over custom ones
- trivial to 3D print, using mostly PLA with no supports
- modular, relegating advanced functions to addons and optional parts to print

| SysteMINO | Description | Purpose |
|---|---|---|
| [**Hoverino**](https://github.com/AleGiuseppi/Hoverino)<br><a href="https://github.com/AleGiuseppi/Hoverino"><img src="images/hoverino.jpg" width="170" alt="Render of Hoverino"></a> | Air levitator: a ball in a vertical tube, held up by the air of a blower and controlled by an Arduino Uno. | Used to demonstrate PID control on a real plant: what each term does, sensor faults, and a digital twin on the PC. |
| [**PIDgeon**](https://github.com/AleGiuseppi/PIDgeon)<br><a href="https://github.com/AleGiuseppi/PIDgeon"><img src="images/pidgeon.svg" width="110" alt="The pigeon of PIDgeon"></a> | Software demonstrator of a simulated drone, and an oven, under PID control. | PID tuning step by step, in twelve guided lessons: windup, noise, disturbances, feed-forward, Ziegler-Nichols. A companion [web page](https://alegiuseppi.github.io/pidgeon-web/) lets the students try the tuning. |
| [**Guitarina**](https://github.com/AleGiuseppi/Guitarina)<br><a href="https://github.com/AleGiuseppi/Guitarina"><img src="images/guitarina.jpg" width="170" alt="Render of Guitarina"></a> | Four strings on a printed frame, each tuned by a gear motor and plucked by a servo, heard through a pickup by an ESP32-S3. | Guitar tuning as feedback control: the note heard is the measurement, the angle of the motor is the control input. Simple melodies can be played combining scheduling optimization and control theory. |
| **Pendolino**<br>*TBC* | Double pendulum: the first link driven by a motor, an encoder at the elbow and a camera looking at it. | Nonlinear and chaotic dynamics, and models learnt from data (SINDy, DMD) on a real plant. |
| **Motorino**<br>*TBC* | DC gear motor with an encoder turning an arm, controlled by an ESP32-S3, with knobs to set the gains. | Speed and position control: from ON/OFF to PID step by step, and relay auto-tuning with Ziegler-Nichols. |
| **Misurino**<br>*TBC* | An ultrasonic distance sensor on a servo, sweeping like a sonar; an IMU and other sensors to come. | Measurement and signal conditioning: noise, outliers, and moving-average, exponential and median filters. |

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


## Licence

© 2026 Alessandro Giuseppi. Every SysteMINO, and this index, is released under the [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE) licence (CC BY-NC 4.0).

- **Allowed:** using, building, changing and sharing them for research, teaching and personal use, giving credit: «SysteMINI, Alessandro Giuseppi», with a link to the repository.
- **Not allowed:** commercial use. For that, contact the author.
