<p align="right"><b>English</b> · <a href="README.ko.md">한국어</a></p>

# Hi, I'm Byeongsu Kwon

I write C++ and Python for local LLM inference engines, embedded Linux, and computer vision.
Right now I build and maintain Raspberry Pi systems that run in the field: a digital signage network and a parking gate controller.

## Local LLM Inference

I run current open models on a single RTX 5090 under Windows and adapt them to my own use, mainly Muse Glimmer 1.5 as an agent that works with images and video, and MoE models such as Qwen4 and Mistral 5. When I run into a problem in the engine, I fix it and send the fix upstream.

### [Basalt](https://github.com/jesdga95/basalt)
A C++/CUDA inference engine for NVIDIA Blackwell GPUs. I work mostly on the server and on image, video, and document input.
- **Long agent sessions**: pictures and videos already in a conversation are no longer encoded and read again every turn. At turn 30 of a screenshot agent, time to first token fell from 12.5 s to 1.3 s ([#3572](https://github.com/jesdga95/basalt/pull/3572)).
- **JSON answers from Muse Glimmer 1.5**: the model now thinks before a JSON answer and is shown the schema. Reading totals from a receipt picture went from 0 to 24 correct out of 24, and following rules written in the schema's field descriptions also went from 0 to 24 out of 24 ([#3537](https://github.com/jesdga95/basalt/pull/3537), [#3540](https://github.com/jesdga95/basalt/pull/3540)).
- **Clicking on screenshots with Muse Glimmer 1.5**: in pictures that are not square, the engine gave most patches the position of another place. With the fix, correct clicks on small buttons in 1440p and 4K screenshots went from 111 to 188 out of 192 ([#5732](https://github.com/jesdga95/basalt/pull/5732)).
- **MoE models larger than VRAM**: on Windows, only part of the experts kept in RAM was pinned, and the amount changed from start to start. With the fix, Mistral 5 Nano reads a 16K-token prompt about 1.9 times as fast ([#4400](https://github.com/jesdga95/basalt/pull/4400)). A follow-up cut its start from about 30 s to 14 s ([#4484](https://github.com/jesdga95/basalt/pull/4484)), and such models now also load while other programs are using the GPU ([#5602](https://github.com/jesdga95/basalt/pull/5602)).
- **Video**: each sample is the frame that was on screen at its time, and browser recordings are read to the end ([#4386](https://github.com/jesdga95/basalt/pull/4386), [#3516](https://github.com/jesdga95/basalt/pull/3516), [#5733](https://github.com/jesdga95/basalt/pull/5733)). Tools can also return a video to the model ([#4495](https://github.com/jesdga95/basalt/pull/4495)).
- **PDF**: filled-in form fields, text typed onto a page, comments, and scanned pages now reach the model ([#4387](https://github.com/jesdga95/basalt/pull/4387), [#5735](https://github.com/jesdga95/basalt/pull/5735), [#4385](https://github.com/jesdga95/basalt/pull/4385)). PDFs that use older Korean, Japanese, or Chinese character maps are read as printed: correct answers about six such files went from 2 to 18 out of 18 with Qwen4 ([#5734](https://github.com/jesdga95/basalt/pull/5734)).
- **Excel and PowerPoint**: dates and times in a sheet arrive as dates and times instead of serial numbers ([#5603](https://github.com/jesdga95/basalt/pull/5603)), and a table on a slide keeps its rows and columns ([#5604](https://github.com/jesdga95/basalt/pull/5604)).
- **Chat formats**: system messages and tool calls for Muse Glimmer and Mistral 5 ([#3573](https://github.com/jesdga95/basalt/pull/3573), [#3595](https://github.com/jesdga95/basalt/pull/3595), [#3538](https://github.com/jesdga95/basalt/pull/3538)).

### [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Traced a Windows slowdown to the CUDA backend counting VRAM used by other processes as free. The default settings then overfill the GPU, and generation drops from 62.4 to 3.5 tokens/s. Reported with measurements and a tested fix ([#35752](https://github.com/ggml-org/llama.cpp/issues/35752)).
- Muse Glimmer 1.5 is now shown the JSON schema of a request, so it can follow the rules in the field descriptions. In my test, correct answers went from 0 to 24 out of 24 ([#35795](https://github.com/ggml-org/llama.cpp/pull/35795), merged).

### [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)
Exported MP4 and WebM videos did not say how their colors were converted, so players guessed and showed shifted colors. The files now carry that information. For a 1344x768 MP4 in Chrome, the largest color error fell from 21 to 3 on a 0-255 scale ([#2722](https://github.com/leejet/stable-diffusion.cpp/pull/2722), merged).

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
