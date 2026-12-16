# Bottling Plant Simulation

An animated bottling plant built in LabVIEW. Enter the correct password on the on-screen keypad and the plant runs a full cycle by itself, from mixing the liquid to stacking the finished box.

![Both supply tanks pumping into the mixer](screenshots/02-filling-mixer.png)

| | |
|---|---|
| **Course** | [fill in] |
| **Student** | [fill in] |
| **TA** | [fill in] |
| **Main VI** | `Final_project.vi` |
| **Built with** | LabVIEW 2025 Q3 (32-bit), LabVIEW DSC Module 2025 Q3 (32-bit) |

## Contents

- [Features](#features)
- [Process walkthrough](#process-walkthrough)
- [Requirements](#requirements)
- [How to run](#how-to-run)
- [How to use](#how-to-use)
- [How it works](#how-it-works)
- [Front panel object map](#front-panel-object-map)
- [Known limitations](#known-limitations)
- [Files](#files)

## Features

- Password-protected start with an on-screen keypad
- Automatic process with 19 animation stages
- Live tank and mixer levels
- Pipes, pumps and valve that change colour when active
- Moving bottle, press and forklift, plus a two-position robot arm
- Full reset of values and positions each time the program starts

## Process walkthrough

| 1. Enter the password | 2. Fill the mixer |
|---|---|
| ![Password entered on the keypad](screenshots/01-password-entry.png) | ![Tanks pumping into the mixer](screenshots/02-filling-mixer.png) |
| The digits are masked on the display. | Both pumps run and the mixer blades spin. |

| 3. Fill the bottle | 4. Press comes down |
|---|---|
| ![Mixer emptying into the bottle](screenshots/03-filling-bottle.png) | ![Press lowering onto the bottle](screenshots/04-press-lowering.png) |
| The outlet valve opens and the mixer empties. | The bottle rides to the press, which grips it. |

| 5. Carry the bottle | 6. Second conveyor |
|---|---|
| ![Press carrying the bottle to the right](screenshots/05-carrying-bottle.png) | ![Bottle moving along the second conveyor](screenshots/06-second-conveyor.png) |
| The press lifts the bottle and moves it right. | The bottle rides to the robot arm. |

| 7. Robot arm | 8. Box closes |
|---|---|
| ![Robot arm turned towards the box](screenshots/07-robot-arm.png) | ![Closed box beside the forklift](screenshots/08-box-closed.png) |
| The arm turns and puts the bottle in the box. | The box is ready for the forklift. |

| 9. Forklift | 10. Box stacked |
|---|---|
| ![Forklift driving to the stack](screenshots/09-forklift.png) | ![Box on top of the stack](screenshots/10-box-stacked.png) |
| The forklift drives to the stack. | The box appears on top, then the forklift returns. |

## Requirements

| To run | You need |
|---|---|
| The VI | LabVIEW 2025 Q3 (32-bit) and LabVIEW DSC Module 2025 Q3 (32-bit) |
| The EXE | LabVIEW Run-Time Engine 2025 Q3 (32-bit) and DSC Runtime 2025 Q3 |

The DSC Module provides the 2D pipes, pumps and valve. If you have an installer build that includes both runtimes, you don't need to install them separately.

## How to run

### From the VI

1. Open the main VI in LabVIEW 2025 Q3 (32-bit).
2. Click **Run**.

### From the EXE

1. Install the two runtimes listed above, or use an installer that includes them.
2. Keep all the files in the `Final_project` folder together.
3. Run `Final_project/Application.exe`.

### Rebuilding the EXE

In LabVIEW, use **Tools → Build Application (EXE) from VI**. Set `Final_project.vi` as the Startup VI and enable DSC Run-Time support.

## How to use

1. Enter the password **`1234`** on the keypad.
2. Press **Enter**. The *Access ok* LED turns on and the process starts.
3. Watch the cycle run. If the window is smaller than the plant, scroll right to follow the bottle.

| Button | Action |
|---|---|
| `0`–`9` | Adds a digit to the password |
| **Clear** | Empties the display |
| **Enter** | Checks the password |
| **EXIT** | Stops the program |

A wrong password shows a "Wrong password" dialog and clears the display.

## How it works

### Program structure

```
Outer Flat Sequence
├── Frame 1: reset all values and positions
└── Frame 2: main While Loop (50 ms per iteration, until EXIT)
    ├── Keypad logic
    └── Enter logic
        ├── Wrong password: show dialog, clear display
        └── Correct password: Access ok, run the animation sequence
```

The program has no Event Structure. The buttons are polled on every loop iteration.

### Keypad logic

1. All keypad buttons feed a Compound Arithmetic (OR) node, which drives a Case Structure.
2. In the True case, each digit is joined to the current display text with Concatenate Strings.
3. A chain of Select functions, one per button, picks the new text. The Select for **Clear** is at the top and returns an empty string.
4. The result is written back to the display.

### Enter logic

**Enter** drives a Case Structure that compares the display with `"1234"`. An inner Case Structure then handles the wrong and correct cases.

### Animation techniques

| Effect | Method |
|---|---|
| Movement | For Loop with a fixed N and a Wait, writing `start ± 6·(i+1)` to the `Position` property |
| Show or hide | `Visible` property |
| Change state or colour | Local variables that switch the Booleans on and off |
| Spinning blades | A Boolean toggled with Not and a Feedback Node |

### Animation frames

The animation is a Flat Sequence inside the correct-password case. Positions are in front panel pixels.

| # | Stage | What happens | Timing |
|---|---|---|---|
| 1 | Start | Pumps and inlet pipes ON; bottle and press reset | Wait 300 ms |
| 2 | Fill mixer | Tanks A and B 30 → 20, Mixer 0 → 100, blades spin | N = 20, 150 ms |
| 3 | Switch flow | Inlet pipes and pumps OFF; outlet pipes and valve ON | – |
| 4 | Fill bottle | Mixer 100 → 0 | N = 20, 150 ms |
| 5 | Close outlet | Outlet pipes and valve OFF; bottle shown as full | – |
| 6 | Bottle to press | Bottle Left 1002 → 1344 | N = 57, 20 ms |
| 7 | Press down | Press Top 360 → 558, then a short grip pause | N = 33 |
| 8 | Lift bottle | Bottle Top 643 → 445, press Top 558 → 360 | N = 33 |
| 9 | Pause | – | 600 ms |
| 10 | Carry right | Bottle Left 1344 → 1926, press Left 1320 → 1902 | N = 97 |
| 11 | Lower bottle | Bottle Top 445 → 643, press Top 360 → 558 | N = 33 |
| 12 | Press up | Press Top 558 → 360 | N = 33 |
| 13 | Bottle to robot | Bottle Left 1926 → 2304 | N = 63 |
| 14 | Load box | Robot arm turns to the box; bottle hidden | Wait 700 ms |
| 15 | Close box | Robot arm turns back; box closes | Wait 600 ms |
| 16 | Load forklift | Box hidden; forklift turns right | Wait 400 ms |
| 17 | Drive to stack | Forklift Left 2544 → 2820, Top 715 | N = 46 |
| 18 | Stack box | Box moved to Left 2976, Top 573, then shown | Wait 600 ms |
| 19 | Forklift returns | Forklift turns left, Left 2820 → 2544, Top 720 | N = 46 |

### Reset values

Outer Frame 1 sets these each time the program starts.

| Object | Value |
|---|---|
| Tank A, Tank B | 30 |
| Mixer Level | 0 |
| Password display | Empty |
| Access ok | False |
| Pipes, pumps, valve, blades, press, robot arm, box, forklift | False |

| Object | Left | Top | Visible |
|---|---|---|---|
| Bottle | 1002 | 643 | True |
| Press | 1320 | 360 | – |
| Box | 2406 | 744 | True |
| Forklift | 2544 | 720 | – |

## Front panel object map

### Indicators and controls

| Object | Type | Notes |
|---|---|---|
| Tank A | Tank indicator | Green, range 0–30, starts at 30 |
| Tank B | Tank indicator | Blue, range 0–30, starts at 30 |
| Mixer Level | Tank indicator | Orange, range 0–100 |
| `password_display` | String indicator | Shows the entered password |
| Access ok | LED | On after the correct password |
| `0`–`9`, Clear, Enter | OK buttons | Latch when released |
| EXIT | Button | Stops the main loop |

### Process Booleans

| Object | Represents | OFF | ON |
|---|---|---|---|
| Boolean, Boolean 2, 3, 5, 6, 7 | Pipe A pieces | Grey | Green |
| Boolean 4 | Pump A | Stopped | Running |
| Boolean 8 | Pump B | Stopped | Running |
| Boolean 9, 10, 11 | Pipe B pieces | Grey | Blue |
| Boolean 12, 13 | Mixer outlet pipe | Grey | Orange |
| Boolean 14 | Outlet valve | Closed | Open |
| Boolean 15 | Bottle | Empty | Full |
| Boolean 16 | Mixer blades | Position 1 | Position 2 |
| Boolean 17 | Press | – | – |
| Boolean 18 | Robot arm | Faces left | Faces the box |
| Boolean 19 | Box | Open | Closed |
| Boolean 20 | Forklift | Faces left | Faces right |

The pipes, pumps and valve are DSC 2D Controls. The bottle, robot arm, box, forklift and mixer blades are custom controls.

## Known limitations

- **EXIT does not respond during the animation.** The For Loops run inside the sequence, so the main loop cannot check the button until the cycle ends.
- **Positions are fixed pixel values.** Moving or resizing objects on the front panel means updating the positions in the block diagram.
- **The password is hard-coded** as `1234` in the block diagram.

## Files

| Path | Description |
|---|---|
| `Final_project - Copy.vi` | Main VI (an identical copy of `Final_project.vi`) |
| `Final_project/Application.exe` | Built executable |
| `Final_project/Application.ini`, `Application.aliases` | Settings files used by the executable |
| `screenshots/` | Images used in this README |
| `README.md` | This file |
