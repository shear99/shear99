<p align="right"><b>English</b> · <a href="README.ko.md">한국어</a></p>

# Hi, I'm Byeongsu Kwon

I work mostly in C++ and Python, with a focus on embedded systems and computer vision.
I build and run Raspberry Pi–based systems that are in real use, including digital signage and a vehicle access gate.

## Projects

### [PoseNavigator](https://github.com/shear99/PoseNavigator)
Real-time posing guide for portrait photography.
Keypoints from ViTPose are turned into a graph, and a Graph Attention Network compares the current pose against a reference pose, highlighting the joints that need adjusting.

`Python` `Pose Estimation` `GAT`

### [VisionCraft: Smart Factory](https://github.com/VisionCraft2025)
Team project from an embedded software training program.
A smart factory line that sorts PET bottles with a camera, talks to devices over MQTT, and monitors everything from a Qt dashboard.

`C++` `Qt` `MQTT` `OpenCV`

### [Smart Digital Signage](https://github.com/shear99/smart-signage)
A server pushes videos, captions, and event schedules to Raspberry Pi displays, where a C++/Qt client shows them.
Downloads are staged and verified before going live, so the screen never plays a half-written file and always falls back to the last good content.

`C++` `Qt/QML` `Python` `WebSocket` `Raspberry Pi`

### [Parking Gate & License Plate Recognition](https://github.com/shear99/parking-gate-system)
Adds remote control and plate recognition to an existing parking barrier.
The Pi reads plates from the camera feed, decides whether to let the car in, and sends the command to the barrier's controller over MQTT and RS232. The repo also covers how the plate recognition models were trained and evaluated.

`C++` `Python` `MQTT` `RS232` `Computer Vision`

## Tech Stack

| Area | Tools |
| --- | --- |
| Languages | C++, Python |
| GUI | Qt, QML |
| Embedded & Communication | Raspberry Pi, ESP32 (KC868-A6), MQTT, RS232 |
| Vision | OpenCV, license plate recognition, pose estimation |
| Environment | Linux, CMake |
