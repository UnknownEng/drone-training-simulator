# Drone Training Simulator

**by AeroMaverick Technologies**

Offline PC simulator for pilot training on **multirotors, fixed wing, VTOL, helicopters and rockets**. Each aircraft flies with its own ArduPilot parameter file on a built-in ArduPilot-compatible flight controller. Multirotors can also fly on the real ArduPilot firmware, which is included and starts with one click.

![QuadPlane VTOL transitioning to forward flight](screenshots/vtol-transition.png)

## Download

**[Download for Windows (64-bit)](https://github.com/UnknownEng/drone-training-simulator/releases/latest)**: open the latest release and download the `.zip` under **Assets**. No installation, works fully offline.

1. Download the zip and extract it (right-click → **Extract All**).
2. Open the extracted folder and run **DroneTrainingSimulator.exe**.
3. If Windows shows "Windows protected your PC", click **More info → Run anyway**. The app is not code-signed yet.

**Requirements:** Windows 10 or 11 (64-bit), a graphics card with DirectX 11 / WebGL 2, 8 GB RAM recommended, about 300 MB of disk space. A gamepad or an RC transmitter in USB joystick mode is optional; the keyboard works too.

The full user manual opens from **User manual** in the app's main menu.

## Activation (demo key required)

This is an **evaluation build**. On first launch it shows an activation screen with a short **Machine ID**. The app will not run until it is activated with a license key.

1. Open the app and copy your **Machine ID** (there's a Copy button).
2. Request a key: [**open an issue**](https://github.com/UnknownEng/drone-training-simulator/issues/new?title=Demo%20key%20request&body=Machine%20ID:%20) and paste your Machine ID, or contact AeroMaverick Technologies.
3. Paste the key you receive into the activation screen and click **Activate**.

A demo key is valid for **2 days from activation** and is tied to the one computer it was issued for. Please don't share the app or your key. See `EVALUATION-NOTICE.txt` in the download for the full terms.

## What's new in v0.3

- **Every major aircraft type**, each with its own flight controller and ArduPilot parameters:

  | Type | Built-in aircraft | Flight controller |
  |---|---|---|
  | Multirotor | 22 models: tiny whoop, cinewhoop, FPV freestyle and race quads, long-range, camera and survey drones, hexa, Y6, octa, X8 sprayer, deca, 60 kg dodeca heavy-lifter | ArduCopter-compatible, or the real ArduPilot firmware |
  | Fixed wing | Trainer, FPV flying wing, V-tail long-range, motor glider, catapult-launched survey UAV, twin-engine cargo, aerobatic plane, rocket-assisted take-off | ArduPlane-compatible |
  | VTOL | QuadPlane, heavy octo-quadplane, tiltrotor, tailsitter | ArduPlane QuadPlane-compatible, with hover-to-cruise transitions both ways |
  | Helicopter | 450 and 700 class | ArduCopter helicopter outputs: swashplate, governor, tail rotor |
  | Rocket | Model rocket, high-power rocket with drogue and main parachutes, two-stage sounding rocket | Rocket flight computer: ignition, staging, apogee, parachutes |
  | Rocket VTVL | Thrust-vectored rocket hopper that takes off and lands vertically | ArduCopter-compatible, with gimbal outputs |

- **New physics:** wings with stall, propeller wash and tail downwash; tilting rotors; helicopter rotor head; gimballed rocket engine with propellant burn; solid rocket motors with staging; parachutes; wheels; hand, catapult and rail launches.
- **New missions:** fixed-wing circuit and runway landing, VTOL transition and pad landing, first helicopter hover, rocket launch and recovery, rocket hop to a landing pad.
- **Your own aircraft of any type:** load its `.param` file; the type is detected automatically. The physical model (wings, motors, tail, launch, parachutes) is editable, and the 3D view is drawn from it.
- Every built-in aircraft passes an automated test flight, including one in 6 m/s gusting wind.

## Features

- **Real ArduPilot firmware, built in:** **Flight controller → Start ArduPilot** runs the official ArduCopter firmware as the flight controller, with the drone's own parameter file. No Linux or WSL is needed. Mission Planner or QGroundControl can watch the flight at TCP `127.0.0.1:5762`. (Multirotors; the other aircraft types use the built-in controllers.)
- **ArduPilot-compatible controllers:** built-in ArduCopter-, ArduPlane- and QuadPlane-compatible controllers read real `.param` files. They cover rate/angle PIDs with input shaping, altitude, speed and position control (TECS and L1 for planes), flight modes (STABILIZE, ALT_HOLD, LOITER, POSHOLD, RTL, LAND, GUIDED, FBWA, CRUISE, AUTO, QHOVER, QLOITER, QLAND and more) and failsafes.
- **Your own drones:** the "Add your aircraft" wizard builds a flyable multirotor model from the drone's `.param` file plus its mass, size, propellers and battery. It checks the thrust-to-weight ratio and the battery settings.
- **Flight physics:** a 6-DOF model with:
  - motor spin-up lag, thrust curves and battery voltage sag;
  - ground effect, vortex-ring state and rotor drag;
  - wing aerodynamics through the stall, for planes, VTOLs and tailsitters;
  - wind with gusts and turbulence;
  - landing-gear contact and collisions with trees, buildings and wires.
- **Real terrain:** load a GeoTIFF elevation model of your training area (SRTM, Copernicus, national LiDAR). ArduPilot starts at that location.
- **Flight-log tools:** load a real ArduPilot flight log (`.bin`) to calibrate a drone's model. You can also replay the flight and compare the simulator with the real aircraft.
- **Training:** 17 missions, from first hover to advanced drills (gate course, wind and gusts, GPS failure, low battery, motor failure, fixed-wing circuits, VTOL transitions, rockets).
  - Scoring, debriefs and training records.
  - An instructor panel injects failures and changes the weather.
- **Radio:** gamepads and RC transmitters work as on the real aircraft. Flight modes and the arm, RTL and emergency-stop switches follow the aircraft's own parameters.
- **Views:** chase camera, FPV with an ArduPilot-style OSD and analog video effects, line of sight from the pilot box, and a ground-station panel.
- **Live tuning:** change PID gains in flight and see the effect in the tuning graph and the step-response test.

## Controls

| Key | Action |
|---|---|
| W / S | throttle up / down (Space = 50 %) |
| Arrow keys | pitch and roll |
| A / D | yaw |
| Enter | arm / disarm |
| 1–6 | flight-mode switch |
| H | return to launch |
| C | camera: chase / FPV / line of sight |
| Tab | ground-station panel |
| G | tuning graph |
| F1 | all controls |
| B | on-screen controls bar (shows your gamepad or transmitter controls when one is connected) |
| Esc | pause / menu |

Gamepads and RC transmitters work as on the real aircraft; calibrate them under **Controller setup**.

**Flying the new aircraft types:**
- **Fixed wing:** select **FBWA** and go to full throttle to take off from the runway, or use **TAKEOFF** for an automatic take-off. Hand, catapult and rocket-assisted launches fire at full throttle.
- **VTOL:** take off in **QHOVER**, switch to **FBWA** or **CRUISE** to transition to forward flight, then **QLOITER**, **QLAND** or **QRTL** to come back to hover.
- **Helicopter:** arm, wait for the rotor to spin up, then fly in **ALT_HOLD** or **STABILIZE**.
- **Rocket:** arm on the pad, then push the throttle fully up to launch.

## Screenshots

| | |
|---|---|
| ![Fixed-wing trainer after an automatic take-off](screenshots/fixed-wing.png) | ![Tiltrotor in forward flight](screenshots/tiltrotor.png) |
| ![700-class helicopter](screenshots/helicopter.png) | ![TVC rocket hopper hovering](screenshots/tvc-hopper.png) |
| ![Two-stage rocket after stage separation](screenshots/rocket-launch.png) | ![Rocket under its drogue parachute](screenshots/rocket-recovery.png) |
| ![Main menu](screenshots/main-menu.png) | ![Aircraft catalog by category](screenshots/aircraft-catalog.png) |
| ![Physical model editor](screenshots/physical-model.png) | ![Real ArduPilot with one click](screenshots/flight-controller.png) |
| ![FPV view with ArduPilot-style OSD](screenshots/fpv-gates.png) | ![Real ArduPilot as the flight controller](screenshots/sitl.png) |
| ![Chase view and ground-station panel](screenshots/chase-gcs.png) | ![Tuning graph and step test](screenshots/tuning.png) |
| ![ArduPilot parameters](screenshots/parameters.png) | ![Real terrain import](screenshots/settings-terrain.png) |

## Flying on the real ArduPilot firmware

1. In the main menu, open **Flight controller** and click **Start ArduPilot**. The firmware starts with the selected drone's parameters.
2. Start a flight. ArduPilot needs about 40 s to get a GPS lock; the app shows a banner until the drone is ready to arm.
3. The first time, Windows Firewall may ask about **ArduCopter.exe**. Either answer works: it only talks to the simulator on this PC.

To use your own ArduPilot SITL build instead (on Linux, in WSL or on another PC), go to **Flight controller → Advanced: external SITL**.

## Accuracy

The built-in aircraft are engineering estimates for their class, with generic names; they are not any manufacturer's data. Replace them with your aircraft's real measurements for training on your own aircraft. The built-in plane, VTOL and rocket controllers follow ArduPilot's design and parameter names but are not the ArduPilot firmware itself.

---

© 2026 AeroMaverick Technologies. All rights reserved.

The download includes ArduPilot (ArduCopter SITL, GPLv3), which runs as a separate program. Its licence and source-code links are in `resources/app/vendor/ardupilot-sitl/NOTICE.txt`. ArduPilot's source code is at https://github.com/ArduPilot/ardupilot.
