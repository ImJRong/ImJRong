### 嵌入式视觉 / 端侧 AI 部署

武汉理工大学电子信息专硕（在读）。

NPU 调度、多线程流水线、实时性调优，指标均为实机实测。



| 项目                                                                                                        | 一句话                                   | 关键指标                      |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------- |
| [rk3588-dms-fatigue-monitor](https://github.com/ImJRong/rk3588-dms-fatigue-monitor)                       | 驾驶员疲劳监测，双模型上 NPU，几何判据替代分类模型           | 单帧 22–28 ms，两级流水线         |
| [multi-road-crossing-vehicle-count](https://github.com/ImJRong/multi-road-crossing-vehicle-count)         | 多路口车流统计 Python 原型，YOLOv8n + ByteTrack | ONNX → RKNN INT8 全流程      |
| [multi-road-crossing-vehicle-count-cpp](https://github.com/ImJRong/multi-road-crossing-vehicle-count-cpp) | 上一条的 C++ 移植，RKNN 后端 + MJPEG 网页监控      | 四路并行 71.2 fps             |
| [lane\_deploy](https://github.com/ImJRong/lane_deploy)                                                    | 车道线模型 C++ 部署，两个推理引擎六组对比               | OpenVINO 核显 FP32 69.6 FPS |

**工具链**：C++17 / CMake / OpenCV / RKNN / ONNX Runtime / OpenVINO / Linux

**联系**：RONGG759@hotmail.com

> Embedded vision & on-device AI deployment. All numbers measured on real hardware.
