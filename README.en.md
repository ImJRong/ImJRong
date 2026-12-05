### Embedded Vision / On-Device AI Deployment

[简体中文](README.md) | **English**

M.S. student in Electronic Information at Wuhan University of Technology. I deploy vision models on
edge devices: model conversion and quantization, NPU scheduling, multi-threaded pipelines, and
latency tuning. All numbers below are measured on real hardware.

| Project | What it does | Measured |
|---|---|---|
| [rk3588-dms-fatigue-monitor](https://github.com/ImJRong/rk3588-dms-fatigue-monitor) | Driver fatigue monitoring: two models on the NPU, geometric criteria instead of a classifier | 22–28 ms per frame, two-stage pipeline |
| [multi-road-crossing-vehicle-count](https://github.com/ImJRong/multi-road-crossing-vehicle-count) | Multi-road vehicle counting, Python prototype: YOLOv8n + ByteTrack | ONNX → RKNN INT8 pipeline |
| [multi-road-crossing-vehicle-count-cpp](https://github.com/ImJRong/multi-road-crossing-vehicle-count-cpp) | C++ port of the above: RKNN backend + MJPEG web monitor | 71.2 fps across four streams |
| [lane_deploy](https://github.com/ImJRong/lane_deploy) | Lane detection in C++, six-way comparison of two inference engines | OpenVINO iGPU FP32 69.6 FPS |

**Toolchain**: C++17 / CMake / OpenCV / RKNN / ONNX Runtime / OpenVINO / Linux

**Contact**: RONGG759@hotmail.com
