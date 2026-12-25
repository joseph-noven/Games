<div align="center">

<img src="images/machine-lab-phone.webp" alt="Machine Lab logo and splash screen" width="180">

<h1>
Machine Lab
</h1>
<p>
<strong>Build. Simulate. Experiment.</strong>
</p>
<p>
A browser-based mechanical engineering sandbox for exploring motion,
torque, power and mechanical systems.
</p>

</div>

------------------------------------------------------------------------

## Overview

Machine Lab is an interactive mechanical engineering sandbox. Assemble
machines on a workshop grid, run simulations, and explore how gears,
motors, pulleys, belts and other components work together.

The project combines free building, guided experiments and engineering
challenges in a dark industrial interface. It is built as a standalone
HTML file with embedded CSS and JavaScript.

## Screenshots

### Workshop and simulation

<img src="images/machine-lab.webp" alt="Machine Lab workshop, live instruments and challenge results" width="100%">

### Main menu and challenges

<img src="images/machine-lab-extra.webp" alt="Machine Lab main menu, heavy lift challenge and free build workspace" width="100%">

## Features

- **Free Build:** Create and test machines without task restrictions.
- **Guided Experiments:** Explore gear ratios, flywheel inertia, belt
  transmission and mechanical advantage.
- **Engineering Challenges:** Complete constrained tasks and earn up to
  three stars. Challenges unlock after completing two experiments.
- **Live Simulation:** Monitor rotational speed, torque, power, energy
  and lifting performance.
- **Diagnostics:** Detect disconnected parts, gear gaps or overlaps,
  locked trains and potential motor stalls.
- **Machine Library:** Save, reopen, rename, duplicate and delete
  machines using browser local storage.
- **Workspace Settings:** Adjust simulation speed, grid snapping,
  overlays, sound, volume and reduced motion.

## Components

| Component  | Function                                                               |
|------------|------------------------------------------------------------------------|
| Motor      | Adjustable torque, maximum speed, direction and power                  |
| Gear       | Transfers rotation through meshing teeth, changing speed and direction |
| Pulley     | Transfers rotation through a belt or shared shaft                      |
| Flywheel   | Stores rotational energy and resists speed changes                     |
| Winch drum | Winds or unwinds a rope to lift a load                                 |
| Belt tool  | Connects two rotating components                                       |
| Ball       | Moves under gravity and interacts with surfaces                        |
| Platform   | Adjustable fixed surface with length, angle and friction               |
| Ramp       | Pre-tilted platform for directing balls                                |
| Target     | Goal zone for ball-based tasks                                         |

## Getting Started

1.  Download or clone this repository.
2.  Open `machine-labs.html` in a modern browser.
3.  Choose **Free Build**, **Guided Experiments** or **Engineering
    Challenges**.
4.  Select a component from the library and click or tap the workspace
    to place it.
5.  Select a placed component to edit its properties.
6.  Connect components and press **Play** to run the simulation.

No installation, build process or external dependencies are required. On
mobile, use landscape orientation for the workshop. Fullscreen and
orientation locking depend on browser support and permissions.

## Building Machines

- **Shared shafts:** Place rotating components at the same center to
  make them rotate together.
- **Gear meshes:** Position gear pitch circles so they touch within the
  simulation’s tolerance. Each mesh reverses rotation.
- **Belt drives:** Select the belt tool and tap two rotating parts. A
  belt transfers rotation in the same direction. Select the same pair
  again to remove the belt.
- **Winches:** Clockwise rotation lifts the load. Adjust motor direction
  and transmission ratio to overcome load torque.
- **Stacked parts:** Tap a stack repeatedly to select components
  underneath.

For example, connect a small motor-driven gear to a larger gear. The
larger gear turns more slowly but provides an ideal increase in torque.

## Learning Modes

### Guided Experiments

1.  **Gear Ratios:** Trade rotational speed for torque.
2.  **Flywheel:** Explore inertia and spin-up time.
3.  **Belt Transmission:** Transfer rotation across a distance.
4.  **Mechanical Advantage:** Lift a load using a reduction drive.

Experiments unlock sequentially as they are completed.

### Engineering Challenges

- **Ball Run:** Guide a ball into a target using a limited number of
  platforms.
- **Overdrive:** Increase output gear speed using a limited gear set.
- **Heavy Lift:** Combine transmission stages to raise a heavier load.

Challenges unlock after two experiments. Star ratings depend on the
number of unlocked parts used relative to the task’s par.

## Controls

| Control       | Action                                                          |
|---------------|-----------------------------------------------------------------|
| Play / Pause  | Start or pause the simulation                                   |
| Step          | Advance a small simulation interval                             |
| Reset         | Restore simulation time and moving parts to their initial state |
| Speed         | Choose 0.25x, 1x, 2x or 4x                                      |
| Undo / Redo   | Reverse or restore workspace edits                              |
| Copy / Delete | Duplicate or remove the selected part                           |
| Clear         | Remove user-added parts while retaining fixed task components   |
| Snap          | Toggle 12 cm grid snapping                                      |
| Overlays      | Toggle measurements and vectors                                 |
| Zoom / Fit    | Adjust the workspace view                                       |

### Navigation and Shortcuts

- Drag empty space to pan; use the mouse wheel or pinch to zoom.
- On desktop, drag components from the library into the workspace.
- `Space`: Play or pause.
- `Delete` / `Backspace`: Delete the selected part.
- `D`: Duplicate the selected part.
- `Ctrl+Z` / `Cmd+Z`: Undo.
- `Ctrl+Shift+Z` / `Cmd+Shift+Z`: Redo.
- `Ctrl+S` / `Cmd+S`: Save a machine.
- `Escape`: Dismiss the current overlay or placement tool.

## Instruments and Physics

The instrument panel displays motor speed, torque, input power, output
speed, speed ratio, ideal torque multiplication, rotor kinetic energy
and relevant load or ball measurements. A graph tracks motor and output
RPM over time.

### Key Relationships

- **Gear speed ratio:** Driver teeth / driven teeth, with direction
  reversal.
- **Belt speed ratio:** Driver radius / driven radius.
- **Ideal torque multiplication:** Inverse of the speed ratio magnitude.
- **Rotational kinetic energy:** ½ × moment of inertia × angular
  velocity².
- **Load torque:** Load mass × gravity × drum radius.

The simulation uses a simplified DC-motor torque curve, rigid
components, no belt slip, and Coulomb and viscous friction. It is
intended for learning, not engineering certification or validated design
calculations.

## Saving and Progress

Use **Save** in the workshop to store a named machine. Open **My
Machines** from the main menu to manage saved designs.

Settings, completed tasks, scores and machines are stored locally in the
browser. Clearing browser data may remove them. The Settings screen
includes a separate progress reset.

## Project Structure

``` text
machine-lab/
├── README.md
├── machine-labs.html
└── images/
    ├── machine-lab-phone.webp
    ├── machine-lab.webp
    └── machine-lab-extra.webp
```

The HTML file contains the interface, responsive styling, component
definitions, simulation logic, rendering, audio and local persistence.
The `images` folder contains the README’s visual assets.

## Compatibility

Use a modern browser with JavaScript, Canvas and local storage support.
Audio, fullscreen and orientation locking depend on browser support and
permissions. The workshop is designed for desktop and landscape mobile
use.

## License

No license is specified in the supplied project file. Add a license
before distributing or inviting contributions if appropriate.
