# MACHINE LAB

A browser-based mechanical engineering sandbox for experimenting with
rotational motion, power transmission, mechanical advantage, and basic
physics. Build machines on an interactive workshop grid, run the
simulation, and observe how changes in components affect speed, torque,
and energy.

## Overview

Machine Lab combines a free-building environment with guided experiments
and engineering challenges. Its dark industrial interface includes a
component library, editable properties, live instruments, diagnostics,
and simulation controls.

The project is implemented in a single HTML file with embedded CSS and
JavaScript. No build process or external dependencies are required.

## Features

-   **Free Build:** Create and test machines without task restrictions.
-   **Guided Experiments:** Explore gear ratios, flywheel inertia, belt
    transmission, and mechanical advantage.
-   **Engineering Challenges:** Complete constrained tasks and earn up
    to three stars based on parts used. Challenges unlock after
    completing two experiments.
-   **Live simulation:** Observe motor and output speed, torque, power,
    rotational energy, and lifting performance.
-   **Diagnostics:** Identify disconnected components, gear gaps or
    overlaps, locked trains, and potential motor stalls.
-   **Machine library:** Save, reopen, rename, duplicate, and delete
    machines using browser local storage.
-   **Customizable workspace:** Adjust simulation speed, grid snapping,
    overlays, sound, volume, and reduced motion.

## Components

  -----------------------------------------------------------------------
  Component                           Function
  ----------------------------------- -----------------------------------
  Motor                               Adjustable torque, maximum speed,
                                      direction, and power

  Gear                                Transfers rotation through meshing
                                      teeth; changes speed and direction

  Pulley                              Transfers rotation through a belt
                                      or shared shaft

  Flywheel                            Stores rotational energy and
                                      resists speed changes

  Winch drum                          Winds or unwinds a rope to lift a
                                      load

  Belt tool                           Connects two rotating components

  Ball                                Moves under gravity and interacts
                                      with surfaces and objects

  Platform                            Adjustable fixed surface with
                                      length, angle, and friction

  Ramp                                Pre-tilted platform for directing
                                      balls

  Target                              Goal zone for ball-based tasks
  -----------------------------------------------------------------------

## Getting Started

1.  Open `machine-labs.html` in a modern browser.
2.  Choose **Free Build**, **Guided Experiments**, or **Engineering
    Challenges**.
3.  Select a component from the left-hand library and tap or click the
    workspace to place it.
4.  Select a placed component to edit its properties.
5.  Connect rotating components using shared centers, meshing gears, or
    the belt tool.
6.  Press **Play** to run the simulation and inspect the instruments and
    diagnostics.

On smaller mobile screens, rotate the device to landscape for the
workshop. The app attempts fullscreen and landscape orientation where
supported; browser permissions and device capabilities may limit these
features.

## Building Machines

-   **Shared shafts:** Place rotating parts at the same center to make
    them rotate together.
-   **Gear meshes:** Position gear pitch circles so they touch within
    the simulation's tolerance. Each mesh reverses rotation.
-   **Belt drives:** Select the belt tool and tap two rotating parts. A
    belt transfers rotation in the same direction. Selecting the same
    pair again removes the belt.
-   **Winches:** Clockwise rotation lifts the load. Adjust motor
    direction and transmission ratio to overcome the load torque.
-   **Stacked parts:** Tap a stack repeatedly to select components
    underneath.

For example, mount a small gear on a motor shaft and mesh it with a
larger gear. The larger gear turns more slowly, with an ideal increase
in torque.

## Learning Modes

### Guided Experiments

1.  **Gear Ratios:** Trade rotational speed for torque.
2.  **Flywheel:** Explore inertia and spin-up time.
3.  **Belt Transmission:** Transfer rotation across a distance.
4.  **Mechanical Advantage:** Lift a load using a reduction drive.

Experiments unlock sequentially as they are completed.

### Engineering Challenges

-   **Ball Run:** Guide a ball into a target using a limited number of
    platforms.
-   **Overdrive:** Increase output gear speed using a limited gear set.
-   **Heavy Lift:** Combine transmission stages to raise a heavier load.

Challenges become available after two experiments are completed. Star
ratings depend on the number of unlocked parts used relative to the
task's par.

## Controls

  -----------------------------------------------------------------------
  Control                             Action
  ----------------------------------- -----------------------------------
  Play / Pause                        Start or pause the simulation

  Step                                Advance a small simulation interval

  Reset                               Restore simulation time and moving
                                      parts to their initial state

  Speed selector                      Choose 0.25x, 1x, 2x, or 4x

  Undo / Redo                         Reverse or restore workspace edits

  Copy / Delete                       Duplicate or remove the selected
                                      part

  Clear                               Remove user-added parts while
                                      retaining fixed task components

  Snap                                Toggle 12 cm grid snapping

  Overlays                            Toggle on-workspace measurements
                                      and vectors

  Zoom / Fit                          Adjust the workspace view
  -----------------------------------------------------------------------

### Navigation and keyboard shortcuts

-   Drag empty space to pan; use the mouse wheel or pinch to zoom.
-   On desktop, components can also be dragged from the library into the
    workspace.
-   `Space`: play or pause.
-   `Delete` or `Backspace`: delete the selected part.
-   `D`: duplicate the selected part.
-   `Ctrl+Z` / `Cmd+Z`: undo.
-   `Ctrl+Shift+Z` / `Cmd+Shift+Z`: redo.
-   `Ctrl+S` / `Cmd+S`: save a machine.
-   `Escape`: dismiss the current overlay or placement tool.

## Instruments and Physics

The instrument panel displays motor speed, motor torque, input power,
output speed, speed ratio, ideal torque multiplication, rotor kinetic
energy, and relevant load or ball measurements. The graph tracks motor
and output RPM over time.

Key relationships include:

-   Gear speed ratio = driver teeth / driven teeth (with direction
    reversal).
-   Belt speed ratio = driver radius / driven radius.
-   Ideal torque multiplication = inverse of the speed ratio magnitude.
-   Rotational kinetic energy = 1/2 × moment of inertia × angular
    velocity squared.
-   Load torque = load mass × gravity × drum radius.

The simulation uses a simplified DC-motor torque curve, rigid
components, no belt slip, and Coulomb and viscous friction. It is
intended for learning and experimentation, not engineering certification
or validated design calculations.

## Saving and Progress

Use **Save** in the workshop to store a named machine. Open **My
Machines** from the main menu to manage saved designs. Settings,
completed tasks, scores, and saved machines are stored locally in the
browser.

Local storage is specific to the browser and its storage context.
Clearing browser data may remove saved machines and progress. The
Settings screen includes a separate progress reset.

## Project Structure

``` text
machine-labs.html
```

The HTML file contains the interface, responsive styling, component
definitions, simulation logic, rendering, audio, and local persistence.

## Compatibility

Use a modern browser with JavaScript, Canvas, and local storage support.
Audio, fullscreen, and orientation locking depend on browser support and
permissions. The workshop is designed for desktop and landscape mobile
use.

## License

No license is specified in the supplied project file. Add a license
before distributing or inviting contributions if appropriate.

