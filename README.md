# Grab-it

## Hardware

See the [Grabbit hardware files](hardware/README.md) for the CAD, printable parts, and assembly guides.

![Grabbit robot arm CAD render](hardware/assembly/arm.png)

### Vision-Guided Object Handling on QNX

Grab-It is a vision-guided object-handling project built around QNX 8.0 and a Raspberry Pi 4B. It uses hand pointing to select objects and destination pockets, then classifies the selected object and determines the grip range associated with it.

The project focuses on handling objects such as eggs, cups, and blocks. Instead of selecting objects with a mouse or physical controller, the operator points at a box and holds the gesture for approximately one second. Grab-It identifies the object, checks the destination, and sends a pick request.

The application runs in Python on both a Windows laptop and the QNX Raspberry Pi. It uses the same hand-tracking code and TensorFlow Lite models on both platforms.

---

## Inspiration

Pharmaceutical laboratories and pharmacies handle fragile objects such as glass vials, ampoules, and sample tubes. Handling these objects requires appropriate grip force and reliable operation.

Grab-It explores vision-guided object selection and object-specific grip settings. The operator can select an object and its destination using hand-pointing gestures, while the vision system checks whether the destination is empty before sending a move request.

The project also explores pointing-based interaction as an alternative to requiring users to operate physical buttons or controllers.

## What it does

Grab-It combines hand tracking, pocket detection, object classification, and QNX-based execution.

- **Hand tracking:** Tracks the hand and its 21 landmarks using TensorFlow Lite models.
- **Pointing selection:** Uses the index fingertip to identify a pocket. The fingertip position is averaged over five frames.
- **Dwell confirmation:** Requires the operator to hold a pointing gesture for approximately one second.
- **Object classification:** Learns colour and shape features from examples of eggs, cups, and blocks.
- **Destination validation:** Checks whether the destination pocket is empty before accepting a move.
- **Grip selection:** Associates the detected object with a grip range through the grip configuration.
- **Web interface:** Displays the camera view and recognized pockets, with buttons that replace keyboard controls.
- **Cloud history:** Sends completed moves and health information to a cloud history service in the background.

The vision system sends one pick message per accepted move. It does not directly drive a motor.

## How it works

```text
Camera
   |
   v
Hand Tracker
   |
   v
Pointing Gesture Detection
   |
   v
Pocket Selection
   |
   v
Object Classification
   |
   v
Destination Empty Check
   |
   v
Pick Request
   |
   v
Control Task
```

A move follows two pointing actions:

1. The operator points at the box containing the object and holds for one second.
2. The operator moves their hand away so the object can be classified.
3. Grab-It identifies the object and asks the operator to point where it should go.
4. The operator points at the destination box and holds for one second.
5. Grab-It checks that the destination is empty.
6. If the destination is accepted, the application sends a pick message containing the source box, destination box, object, and grip range.

If the object is unknown, the source is empty, or the destination is occupied or uncertain, the move is refused.

## Technology

| Component | Technology |
|---|---|
| Operating system | QNX 8.0 |
| Target hardware | Raspberry Pi 4B |
| Application | Python |
| Hand tracking | TensorFlow Lite |
| Hand landmarks | 21 landmarks |
| Camera on QNX | QNX camera API through `pv_cam.c` |
| Laptop camera | OpenCV |
| QNX inference runtime | `tflite-runtime` |
| Web interface | Python web UI |
| Cloud history | Vultr and Tiger Data |

The application uses the same hand tracker code and the same two `.tflite` models on the laptop and the QNX Pi. The inference engine differs by platform: OpenCV on the laptop and `tflite-runtime` on QNX. The application selects the appropriate engine automatically.

## QNX implementation

Grab-It runs on QNX 8.0 on the team's Raspberry Pi 4B.

One of the implementation differences is camera access. OpenCV cannot open cameras directly on QNX in this setup, so the project uses a small C helper, `qnx/pv_cam.c`, which reads camera frames through the QNX camera API. Frames are passed to the Python application through `python/qnx_camera.py`.

The QNX web interface provides the camera view and controls because the QNX OpenCV setup does not provide the same window interface used on the laptop.

### Verified QNX results

Verified on November 21 on the team Raspberry Pi 4B:

| Component | Implementation | Result |
|---|---|---|
| Python libraries | NumPy, OpenCV, TensorFlow Lite Runtime | Installed |
| Hand tracking | `python/handtrack_tflite.py` | Palm: 62 ms; landmarks: 28 ms |
| Camera | `qnx/pv_cam.c` and `python/qnx_camera.py` | USB C270, unit 4, 640 × 480 at approximately 19 FPS |
| Web interface | `python/web_ui.py` | Working |
| Complete vision application | `python/pointing.py` | Approximately 8–9 FPS end to end |

The camera is configured to use unit 4 on the team Pi. Unit 1 reports a test pattern.

## Running Grab-It

### 1. Run on a Windows laptop

Double-click:

```bat
run_python.bat
```

On the first run, the script sets up its own Python environment. This takes a few minutes.

The laptop uses the same hand tracker code and `.tflite` models as the QNX Pi.

Hold your hand up to the camera. You should see a green hand skeleton.

### 2. Configure the pockets

Press:

```text
c
```

Draw a box around each pocket in order. Configure four boxes: the three tray pockets followed by the extra box. The positions are saved automatically.

### 3. Capture the empty tray

Clear the tray and keep your hand out of the camera view.

Press:

```text
b
```

This captures the empty pockets.

### 4. Teach the classifier

Place an object in a pocket.

Press `TAB` until that pocket has the white outline. Then select the object:

| Key | Object |
|---|---|
| `1` | Egg |
| `2` | Cup |
| `3` | Block |

Capture 5–10 examples per object, moving the object slightly between examples. Training samples are saved automatically.

### 5. Select the object

Point at the box containing the object and hold for one second.

A blue ring indicates the selection. Pull your hand away after selection. Grab-It identifies the object and asks you to point where it should go.

### 6. Select the destination

Point at the destination box and hold for one second.

An orange ring indicates the destination selection. Pull your hand away. Grab-It checks whether the destination is empty and sends the move if accepted.

The terminal displays a pick message similar to:

```text
[pick] from=1 to=4 obj=egg grip=[80,140]
```

You have 10 seconds to select the destination box.

### Other keyboard controls

| Key | Action |
|---|---|
| `m` | Show what the classifier sees. Pink indicates an object. |
| `x` | Clear training samples. |
| `q` | Quit the application. |
| `TAB` | Change the selected pocket during teaching. |

To use another camera:

```bat
run_python.bat --cam 1
```

Windows may change camera numbers after a reboot.

---

## Running on the QNX Raspberry Pi

The QNX application is started using `run_pi.sh`.

### Start the application

Connect to the Pi:

```bash
ssh qnxuser@192.168.8.247
```

Start Grab-It:

```bash
~/pickvision/run_pi.sh
```

### Stop the application

```bash
~/pickvision/run_pi.sh stop
```

### Open the web interface

On a laptop connected to the same Wi-Fi network, open:

```text
http://192.168.8.247:8080
```

The web interface displays the camera view and provides buttons that replace the keyboard controls. Pocket boxes can also be drawn directly on the picture.

### Update the Pi

On the Windows laptop, double-click:

```text
sync_to_pi.bat
```

This copies the code to the Pi. The Pi keeps its own pocket positions and training samples.

### QNX packages

The following packages were installed from the QNX APK repository:

```text
python3-numpy
python3-opencv
python3-tflite-runtime
```

Their required libraries were installed as well.

## Project structure

The application logic is Python. The C component is used for QNX camera access.

| File or directory | Description |
|---|---|
| `python/pointing.py` | Main application: camera loop, drawing, keyboard controls and web buttons |
| `python/handtrack_tflite.py` | Hand tracker using the two TensorFlow Lite models |
| `python/logic.py` | Pocket boxes, fingertip smoothing, pointing-shape check and dwell selection |
| `python/classifier.py` | Empty, egg, cup and block classification |
| `python/qnx_camera.py` | QNX camera interface |
| `qnx/pv_cam.c` | C helper using the QNX camera API |
| `python/web_ui.py` | Web interface and controls |
| `python/cloud_sync.py` | Background synchronization of moves and health information |
| `cloud/` | Cloud server, dashboard and setup files |
| `run_python.bat` | Starts the application on a laptop |
| `run_pi.sh` | Starts and stops the application on QNX |
| `sync_to_pi.bat` | Copies code to the QNX Pi |

## Cloud history

Grab-It uses Vultr and Tiger Data for cloud-based history.

The robot's vision application runs locally on QNX. Cloud synchronization is performed in the background and is not required for the robot's local operation.

```text
QNX Raspberry Pi
       |
       | Moves and health information
       v
Vultr Server
       |
       v
Tiger Data
       |
       v
Dashboard
```

The Pi queues information to disk when offline. The cloud service stores move and health records, while the dashboard displays move history, completion information, reaction time, frames on time, and charts.

The Tiger Data setup uses the `moves` and `health` hypertables and a `health_1m` continuous aggregate.

**The operating principle is: real-time operation on the device, history in the cloud.**

## Current development status

The following describes the implementation status documented during development.

| Area | Status |
|---|---|
| Python vision application on laptop | Working |
| Hand tracking with TensorFlow Lite | Working |
| Pointing gesture and dwell selection | Working |
| Four pocket configuration | Working |
| Colour and shape classifier | Working |
| Destination empty check | Working |
| QNX 8.0 vision application | Verified on team Pi |
| QNX camera access | Working through `pv_cam.c` |
| QNX web interface | Working |
| Cloud history service | Live and tested |
| Full arm-control integration | Not yet completed |
| Control task receiving pick requests | Not yet completed |
| Saved arm positions for the four boxes | Not yet completed |

The vision application currently produces pick requests. Integration with the team's motor-control task remains a separate development step.

## Known limitations

- The arm is not yet wired into the vision application.
- The control task that receives pick requests and coordinates the motors is not yet complete.
- Pointing, dwell and classification have been tested on the laptop; the equivalent real-hand test using the Pi camera was still outstanding in the supplied development notes.
- Lighting changes can affect empty-pocket detection. Capture a new empty-tray image with `b` when lighting changes.
- The camera must see the operator's palm and whole hand for hand tracking.
- The classifier needs suitable examples under the lighting and camera position used for operation.

## Repository

Source code:

[Grab-It on GitHub](https://github.com/Clean-earthw/grabit/tree/main)


