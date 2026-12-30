# Floating-waste-cleaner-# 🌊 Floating Waste Cleaner for Water Bodies

> **Team HydroBotix** · Problem Statement **EW25** · Theme: *Environment, Water and Waste*
> Built during the 24-hour Hardware Hackathon at **KPR Institute of Engineering and Technology**, Coimbatore (2026)

A low-cost floating prototype that **removes plastic bottles, wrappers and other light debris from the surface of lakes and rivers**, stopping waste before it clogs the water. It moves on dual paddle wheels, steers without a rudder, and lifts waste with an inclined mesh conveyor, all controlled with just **three switches**.

![Prototype](images/prototype.png)

| | |
| --- | --- |
| 🎥 **Demo video** | [Watch on Google Drive](https://drive.google.com/file/d/1_uyXeBkN8sVXD32FoAo2rm8h2ib51ygB/view?usp=drivesdk) |
| 📄 **Project report** | [`docs/Hydrobotix_Project_Report.pdf`](docs/Hydrobotix_Project_Report.pdf) |
| 🧰 **Bill of materials** | [`hardware/BOM.md`](hardware/BOM.md) |
| 🔌 **Build & operation guide** | [`hardware/BUILD_GUIDE.md`](hardware/BUILD_GUIDE.md) |

---

## The problem

Floating litter keeps accumulating on rivers and lakes because surface cleaning is irregular. Manual cleaning with nets is slow, labour-intensive and sometimes unsafe. Skimmer boats work well but are expensive to buy, run and maintain. Small remote-controlled cleaners add electronics, wireless modules and software cost.

## Our solution

A simple, buildable, affordable surface cleaner that works in three stages:

1. **Navigate**: two paddle wheels (BO gear motors) move and steer the prototype.
2. **Lift**: an inclined, motorized mesh conveyor scoops waste off the surface.
3. **Collect**: debris is carried up the chute into a collection area while water drains back through the mesh.

![Workflow](images/workflow.png)

## Key features

- **Low-cost hull** from PVC pipe, 3 sealed plastic bottles, sun board and wooden pieces
- **Differential paddle steering**: no rudder needed
- **Inclined mesh conveyor**: water drains back, solid waste is held
- **Three-switch manual control**: minimal training needed
- **Quick-swap lithium cells**: 3 spare cells, no on-board charging module

## How it works

![Block diagram](images/block-diagram.png)

| Switch | Controls |
| --- | --- |
| Switch 1 | Left paddle motor (BO gear motor) |
| Switch 2 | Right paddle motor (BO gear motor) |
| Switch 3 | Both conveyor motors (2 × BO gear motors) |

### Differential paddle steering

![Steering](images/differential-steering.png)

| Switch 1 (Left) | Switch 2 (Right) | Movement |
| --- | --- | --- |
| ON | ON | Drives straight |
| ON | OFF | Turns right |
| OFF | ON | Turns left |
| OFF | OFF | Stops |

## Results

Built and demonstrated during the 24-hour hackathon. The functional results:

| Function | Result |
| --- | --- |
| Buoyancy | PVC pipe, sealed bottles and sun board keep the prototype afloat |
| Navigation | Dual paddle wheels move it across the water |
| Steering | Differential paddle steering turns it without a rudder |
| Lifting | The inclined mesh conveyor scoops floating waste off the surface |
| Collection | Debris is carried up the chute into the collection area |
| Power | Spare lithium cells swap quickly, no charger on board |

**Possible applications:** small lakes, ponds and temple tanks; canal inlets and drains; campus, park and residential water bodies.

## Photo gallery

| | |
| --- | --- |
| ![Close-up of the prototype](images/prototype-closeup.png) | ![Prototype with presentation setup](images/setup-with-block-diagram.png) |
| **Close-up:** inclined mesh conveyor, yellow BO gear motors, paddle wheel, collection tray and bottle float | **Hackathon setup:** prototype with the 3-switch control and battery holder, shown with the system block diagram and project slides |

## Demonstration & presentation

| Event | Details |
| --- | --- |
| Hardware Hackathon, KPR Institute of Engineering and Technology | Prototype built and presented to faculty on 5 December 2026 (24-hour hackathon); photographs and discussion documented in the [project report](docs/Hydrobotix_Project_Report.pdf) (Chapter 4) |
| Mini project evaluation | Report submitted for mini project evaluation (Department of ECE) |

## Scope and limitations

This is an electromechanical hardware prototype focused on physical debris collection. It does **not** include water-quality sensing, waterproofing or autonomous control, and it has not yet been trialled in real rivers or lakes.

## Future scope

- **Scale up**: larger hull and higher debris capacity
- **Waterproofing**: sealed enclosures for motors, switches and battery
- **Automation**: automated or remote control instead of manual switches
- **Water-quality checks**: analog TDS and turbidity sensors with an Arduino
- **Charging**: charger module or solar charge controller
- **Real-world trials** in actual lakes and rivers

## Sustainable Development Goals

Supports **SDG 6 (Clean Water and Sanitation)** and **SDG 14 (Life Below Water)**.

## Repository structure

```
hydrobotix-floating-waste-cleaner/
├── README.md
├── docs/
│   └── Hydrobotix_Project_Report.pdf
├── hardware/
│   ├── BOM.md
│   └── BUILD_GUIDE.md
└── images/                 # diagrams and prototype photos
```

## Team HydroBotix

Avanthika T U · Mitra S · Nikhithaa S · Nishitha S · Sankamithra L
Department of Electronics and Communication Engineering, KPR Institute of Engineering and Technology (Autonomous), Coimbatore.
