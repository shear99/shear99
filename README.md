<p align="right"><b>English</b> · <a href="README.ko.md">한국어</a></p>

# Hi, I'm Byeongsu Kwon

I write C++ and Python for local LLM inference engines, embedded Linux, and computer vision.
Right now I build and maintain Raspberry Pi systems that run in the field: a digital signage network and a parking gate controller.

## Local LLM Inference

I contribute to open-source engines that run LLMs on a local GPU, and test on an RTX 5090 under Windows.

### [Basalt](https://github.com/jesdga95/basalt) ([20+ merged pull requests](https://github.com/jesdga95/basalt/pulls?q=is%3Apr+author%3Ashear99+is%3Amerged))
A C++/CUDA inference engine for NVIDIA Blackwell GPUs. I work mostly on the server and on image, video, and document input.
- **Long agent sessions**: pictures and videos already in a conversation are no longer encoded and read again every turn. At turn 30 of a screenshot agent, time to first token fell from 12.5 s to 1.3 s ([#3572](https://github.com/jesdga95/basalt/pull/3572)).
- **Video**: each sample is the frame that was on screen at its time, and browser recordings are read to the end ([#4386](https://github.com/jesdga95/basalt/pull/4386), [#3516](https://github.com/jesdga95/basalt/pull/3516)).
- **Documents**: filled-in PDF form fields and scanned pages now reach the model ([#4387](https://github.com/jesdga95/basalt/pull/4387), [#4385](https://github.com/jesdga95/basalt/pull/4385)).
- **Chat formats**: system messages, tool calls, and JSON output for Muse Glimmer and Mistral 5 ([#3573](https://github.com/jesdga95/basalt/pull/3573), [#3595](https://github.com/jesdga95/basalt/pull/3595), [#3537](https://github.com/jesdga95/basalt/pull/3537)).

### [llama.cpp](https://github.com/ggml-org/llama.cpp)
Traced a Windows slowdown to the CUDA backend counting VRAM used by other processes as free. The default settings then overfill the GPU, and generation drops from 62.4 to 3.5 tokens/s. Reported with measurements and a tested fix ([#35752](https://github.com/ggml-org/llama.cpp/issues/35752)).

`C++` `CUDA` `Python` `LLM Inference` `Multimodal`

## Projects

### [Smart Digital Signage](https://github.com/shear99/smart-signage)
A server publishes videos, captions, and floor-by-floor event schedules, and Raspberry Pi displays pick them up over WebSocket.
A Python agent downloads each release with resumable HTTP Range requests, checks every file's SHA-256, and only then swaps it in with an atomic rename, so a failed or partial download never reaches the screen.
On the device, a C++/Qt client watches the active bundle, waits for the current video to finish before changing the playlist, and chooses the output screen by DRM connector and EDID.

`C++20` `Qt 6/QML` `Python` `WebSocket` `Raspberry Pi`

### [Parking Gate Controller](https://github.com/shear99/parking-gate-system)
Remote control and license plate recognition added to an existing parking barrier.
Web requests go through a server coordinator to an agent on the Pi, which checks command TTL and device state and merges duplicate open/close requests before anything is sent.
Commands travel over MQTT to a KC868-A6 board and then as raw RS232 frames to the barrier's own controller. The agent tracks "the board received it" separately from "the barrier actually moved," since the gate can also be opened by a remote or a sensor.
Plate recognition runs on the Pi with OpenCV and ONNX Runtime: detect the plate inside an entry-lane ROI, crop it, then OCR it.

`C++20` `MQTT` `RS232` `OpenCV` `ONNX Runtime`

### [VisionCraft](https://github.com/VisionCraft2025) (team project)
A smart factory demo line that sorts PET bottles with a camera, built during an embedded software training program.
My part was the data side: an MQTT-to-MongoDB bridge that files device logs by type and severity under ULID-based IDs, a remote query tool and Qt viewer for logs and error clips, and TLS for the MQTT links.

`C++` `Qt` `MQTT` `MongoDB`

### [PoseNavigator](https://github.com/shear99/PoseNavigator)
A real-time posing guide for portrait photos (Ajou University SoftCon 2024-2).
Webcam keypoints from ViTPose/MMPose become a 17-node skeleton graph, where each joint carries its position plus weighted direction vectors to its neighbors.
A two-layer Graph Attention Network suggests a better pose, and the overlay pulses on each joint that needs to move, shifting from red to green as you get closer.

`Python` `PyTorch Geometric` `GAT` `MMPose`

## Tech

| Area | Tools |
| --- | --- |
| Languages | C++, Python |
| LLM inference | Basalt, llama.cpp, CUDA |
| UI | Qt, QML |
| Devices & protocols | Raspberry Pi, ESP32 (KC868-A6), MQTT, RS232, WebSocket |
| Vision | OpenCV, ONNX Runtime, pose estimation |
| Build & OS | Linux, CMake |
