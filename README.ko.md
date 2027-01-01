<p align="right"><a href="README.md">English</a> · <b>한국어</b></p>

# 안녕하세요, 권병수입니다.

C++와 Python을 주로 사용하며, 로컬 LLM 추론 엔진, 임베디드 시스템, 컴퓨터 비전에 관심이 있습니다.
Raspberry Pi 기반 안내 화면과 차량 출입 시스템을 개발·운영하고 있습니다.

## 로컬 LLM 추론 엔진

요즘 많이 쓰는 공개 모델을 Windows와 RTX 5090 한 장으로 돌리면서 용도에 맞게 고쳐 씁니다. 이미지와 영상을 다루는 에이전트로 쓰는 Muse Glimmer 1.5, 그리고 Qwen4나 Mistral 5 같은 MoE 모델을 주로 다룹니다. 그 과정에서 엔진의 문제를 찾으면 고쳐서 오픈소스에 올립니다.

### [Basalt](https://github.com/jesdga95/basalt)
NVIDIA Blackwell GPU용 C++/CUDA 추론 엔진입니다. 주로 서버와 이미지·영상·문서 입력 부분을 개선했습니다.
- **긴 에이전트 대화**: 대화에 이미 있는 이미지와 영상을 매번 다시 인코딩하고 읽지 않도록 했습니다. 스크린샷 에이전트의 30번째 턴에서 첫 토큰까지 걸리는 시간이 12.5초에서 1.3초로 줄었습니다 ([#3572](https://github.com/jesdga95/basalt/pull/3572)).
- **Muse Glimmer 1.5의 JSON 답변**: 모델이 JSON으로 답하기 전에 먼저 생각하고, 요청에 담긴 스키마도 볼 수 있도록 했습니다. 영수증 사진 읽기와 스키마의 필드 설명에 적힌 규칙 지키기 시험에서 정답이 각각 24번 중 0번에서 24번으로 늘었습니다 ([#3537](https://github.com/jesdga95/basalt/pull/3537), [#3540](https://github.com/jesdga95/basalt/pull/3540)).
- **Muse Glimmer 1.5의 화면 클릭**: 정사각형이 아닌 이미지에서 패치 대부분에 다른 곳의 위치 정보가 들어가던 문제를 고쳤습니다. 1440p와 4K 스크린샷에서 작은 버튼을 정확히 클릭한 횟수가 192번 중 111번에서 188번으로 늘었습니다 ([#5732](https://github.com/jesdga95/basalt/pull/5732)).
- **VRAM보다 큰 MoE 모델**: Windows에서 RAM에 둔 전문가(expert) 가중치의 일부만 고정되고, 그 양이 실행할 때마다 달라지던 문제를 고쳤습니다. Mistral 5 Nano가 16K 토큰 입력을 읽는 속도가 약 1.9배가 됐습니다 ([#4400](https://github.com/jesdga95/basalt/pull/4400)). 이어서 모델을 시작하는 시간도 약 30초에서 14초로 줄였고 ([#4484](https://github.com/jesdga95/basalt/pull/4484)), 다른 프로그램이 GPU를 쓰고 있을 때도 모델을 불러올 수 있게 했습니다 ([#5602](https://github.com/jesdga95/basalt/pull/5602)).
- **영상**: 각 시점에 실제로 화면에 있던 프레임을 모델에 전달하고, 브라우저로 녹화한 영상을 끝까지 읽도록 했습니다 ([#4386](https://github.com/jesdga95/basalt/pull/4386), [#3516](https://github.com/jesdga95/basalt/pull/3516), [#5733](https://github.com/jesdga95/basalt/pull/5733)). 도구가 돌려준 영상도 모델이 볼 수 있습니다 ([#4495](https://github.com/jesdga95/basalt/pull/4495)).
- **PDF**: 양식에 입력된 값, 페이지 위에 써넣은 글자, 메모, 스캔한 페이지가 모델에 전달되도록 했습니다 ([#4387](https://github.com/jesdga95/basalt/pull/4387), [#5735](https://github.com/jesdga95/basalt/pull/5735), [#4385](https://github.com/jesdga95/basalt/pull/4385)). 예전 방식의 한국어·일본어·중국어 문자표를 쓰는 PDF도 인쇄된 그대로 읽습니다. 이런 PDF 6개로 시험했을 때 Qwen4의 정답이 18개 중 2개에서 18개로 늘었습니다 ([#5734](https://github.com/jesdga95/basalt/pull/5734)).
- **Excel과 PowerPoint**: 시트의 날짜와 시간이 일련번호가 아닌 날짜와 시간으로 전달되고 ([#5603](https://github.com/jesdga95/basalt/pull/5603)), 슬라이드에 있는 표의 행과 열이 유지됩니다 ([#5604](https://github.com/jesdga95/basalt/pull/5604)).
- **대화 형식**: Muse Glimmer와 Mistral 5의 시스템 메시지와 도구 호출 처리를 수정했습니다 ([#3573](https://github.com/jesdga95/basalt/pull/3573), [#3595](https://github.com/jesdga95/basalt/pull/3595), [#3538](https://github.com/jesdga95/basalt/pull/3538)).

### [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Windows에서 CUDA 백엔드가 다른 프로세스가 사용 중인 VRAM을 빈 메모리로 계산하는 문제를 찾았습니다. 이 때문에 기본 설정에서 GPU 메모리가 넘쳐 생성 속도가 62.4 tokens/s에서 3.5 tokens/s로 떨어집니다. 측정 결과와 시험해 본 수정 방법을 함께 보고했습니다 ([#35752](https://github.com/ggml-org/llama.cpp/issues/35752)).
- 요청에 담긴 JSON 스키마를 Muse Glimmer 1.5에 보여 줘서, 필드 설명에 적힌 규칙을 지킬 수 있게 했습니다. 직접 시험했을 때 정답이 24번 중 0번에서 24번으로 늘었고, PR이 병합됐습니다 ([#35795](https://github.com/ggml-org/llama.cpp/pull/35795)).

### [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)
저장한 MP4와 WebM 영상에 색 변환 방식이 적혀 있지 않아 플레이어마다 색이 다르게 보이던 문제를 고쳤습니다. 1344x768 MP4를 Chrome에서 볼 때 가장 큰 색 오차가 21에서 3으로 줄었습니다(0~255 기준). PR이 병합됐습니다 ([#2722](https://github.com/leejet/stable-diffusion.cpp/pull/2722)).

`C++` `CUDA` `Python` `LLM Inference` `Multimodal`

## Projects

### [PoseNavigator](https://github.com/shear99/PoseNavigator)
관절 추정과 그래프 신경망을 활용한 인물 촬영 포즈 가이드 프로젝트입니다.
관절 좌표를 그래프 특징으로 구성하고, 모델 출력과 현재 포즈의 차이를 화면에 표시했습니다.

`Python` `Pose Estimation` `GAT`

### [VEDA — VisionCraft 스마트 팩토리](https://github.com/VisionCraft2025)
임베디드 소프트웨어 교육 과정에서 진행한 팀 프로젝트입니다.
카메라 기반 분류, MQTT 장치 통신, Qt 모니터링 화면을 연결한 스마트 팩토리 시스템을 다뤘습니다.

`C++` `Qt` `MQTT` `OpenCV`

### [스마트 디지털 사이니지](https://github.com/shear99/smart-signage)
Python 서버에서 배포한 영상·자막·일정을 Raspberry Pi와 동기화하고, C++/Qt 화면에 표시하는 시스템입니다.
콘텐츠 다운로드와 화면 표시를 분리하고, 새 콘텐츠의 검증이 끝난 뒤 화면을 전환하도록 구성했습니다.

`C++` `Qt/QML` `Python` `WebSocket` `Raspberry Pi`

### [주차 차단기·번호판 인식 시스템](https://github.com/shear99/parking-gate-system)
카메라 영상에서 번호판을 인식하고, Pi의 허용 판단을 MQTT와 A6 보드를 통해 기존 차단기 제어기에 전달하는 시스템입니다.
장치 제어와 번호판 인식 모델의 학습·평가 과정을 함께 정리합니다.

`C++` `Python` `MQTT` `RS232` `Computer Vision`

## Tech Stack

| 분야 | 주로 사용한 기술 |
| --- | --- |
| Languages | C++, Python |
| LLM Inference | Basalt, llama.cpp, CUDA |
| GUI | Qt, QML |
| Embedded & Communication | Raspberry Pi, ESP32/KC868-A6, MQTT, RS232 |
| Vision | OpenCV, 번호판 인식, 관절 추정 |
| Environment | Linux, CMake |
