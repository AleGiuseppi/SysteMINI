# SysteMINI

Small control systems for teaching. Each one is a **SysteMINO**: a prototype that fits on a desk, to print, wire and program, or a simulated one that runs on a PC. They are built for the classroom demos of the course «Automazione» at Sapienza University of Rome.

Each SysteMINO has a repository of its own. This page is the index.

## The prototypes

| SysteMINO | What it is | What it shows | Status |
|---|---|---|---|
| [**Hoverino**](https://github.com/AleGiuseppi/Hoverino)<br><a href="https://github.com/AleGiuseppi/Hoverino"><img src="images/hoverino.jpg" width="170" alt="Render of Hoverino"></a> | Air levitator: a ball in a vertical tube, held up by the air of a blower and controlled by an Arduino Uno. | PID control on a real plant: what each term does, sensor faults, and a digital twin on the PC. | **Working** on the first prototype. The parts to print are a new design, not printed yet. |
| [**PIDgeon**](https://github.com/AleGiuseppi/PIDgeon)<br><a href="https://github.com/AleGiuseppi/PIDgeon"><img src="images/pidgeon.svg" width="110" alt="The pigeon of PIDgeon"></a> | Software only: a simulated drone, and an oven, under PID control. | PID tuning step by step, in twelve guided lessons: windup, noise, disturbances, feed-forward, Ziegler-Nichols. A [web page](https://alegiuseppi.github.io/pidgeon-web/) lets the students try the tuning and get a mark. | **Working.** In Italian. |
| [**Guitarina**](https://github.com/AleGiuseppi/Guitarina)<br><a href="https://github.com/AleGiuseppi/Guitarina"><img src="images/guitarina.jpg" width="170" alt="Render of Guitarina"></a> | Four strings on a printed frame, each tuned by a gear motor and plucked by a servo, heard through a pickup by an ESP32-S3. | Tuning as feedback control: the note heard is the measurement, the angle of the motor is the input. Creep and temperature as disturbances; simple melodies. | **Design**, shown with renders. Not built yet. |

## How each one is organised

Every SysteMINO has the same folders. One that it does not need is simply not there: PIDgeon, which is software only, has no `hardware/`.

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

## Licence

© 2026 Alessandro Giuseppi. Every SysteMINO, and this index, is released under the [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE) licence (CC BY-NC 4.0).

- **Allowed:** using, building, changing and sharing them for research, teaching and personal use, giving credit: «SysteMINI, Alessandro Giuseppi, Sapienza University of Rome», with a link to the repository.
- **Not allowed:** commercial use. For that, contact the author.
