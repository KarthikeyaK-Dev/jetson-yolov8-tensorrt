# jetson-yolov8-tensorrt

> Real-time object detection pipeline on NVIDIA Jetson Orin Nano Super — YOLOv8 optimized via ONNX export and TensorRT INT8 quantization, published as ROS 2 topics for downstream robotics consumers.

![Status](https://img.shields.io/badge/status-active-success) ![Platform](https://img.shields.io/badge/platform-Jetson%20Orin%20Nano-76B900) ![TensorRT](https://img.shields.io/badge/TensorRT-INT8-brightgreen) ![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-blue)

Edge AI perception pipeline turning a CSI camera stream into labeled detections at real-time frame rates on a consumer Jetson board. Built to feed a robot's perception stack — detections land on ROS 2 topics that obstacle-avoidance, tracking, and planning nodes subscribe to.

**Demo video:** _Coming soon — [YouTube link placeholder]_

---

## Hardware

| Component | Part |
|---|---|
| Compute | NVIDIA Jetson Orin Nano Super Developer Kit (945-13766-0007-000) |
| Camera | Arducam IMX708 12 MP CSI (HDR, PDAF) |
| Storage | NVMe SSD (for faster TRT engine builds) |
| Power | 19 V / 4 A DC barrel |

---

## Software Stack

- **JetPack 6.x** (Ubuntu 22.04 L4T)
- **CUDA** + **cuDNN** (JetPack bundled)
- **TensorRT 10.x** — INT8 / FP16 inference engine
- **ONNX Runtime** — model export validation
- **Ultralytics YOLOv8** — training + export
- **OpenCV** (GStreamer backend)
- **ROS 2 Jazzy** — downstream integration

---

## Architecture

```
┌──────────────┐   CSI     ┌──────────────┐   BGR    ┌────────────────┐
│  IMX708 cam  ├──────────►│  GStreamer   ├─────────►│  Preprocessor  │
└──────────────┘           │  capture     │          │  (resize,      │
                           └──────────────┘          │   normalize)   │
                                                     └───────┬────────┘
                                                             │
                                                             ▼
                                                     ┌────────────────┐
                                                     │  TensorRT INT8 │
                                                     │  YOLOv8 engine │
                                                     └───────┬────────┘
                                                             │
                                                             ▼
                                                     ┌────────────────┐
                                                     │  Postprocess   │
                                                     │  (NMS, decode) │
                                                     └───────┬────────┘
                                                             │
┌──────────────────────────────────────┐  /detections        │
│  ROS 2 consumers (Nav2, obstacle,    │◄────────────────────┘
│  tracking, behavior tree)            │
└──────────────────────────────────────┘
```

---

## Features

- [x] ONNX export from Ultralytics YOLOv8 (n, s, m variants)
- [x] TensorRT FP16 engine build
- [x] TensorRT INT8 engine build with calibration dataset
- [x] CSI camera capture via GStreamer
- [x] ROS 2 publisher node (`vision_msgs/Detection2DArray`)
- [x] Real-time inference at production frame rates on Orin Nano
- [ ] Multi-camera support
- [ ] Tracker integration (ByteTrack / BoT-SORT)
- [ ] DeepStream pipeline variant

---

## Quick Start

```bash
# 1. Flash JetPack 6.x on Jetson Orin Nano Super
# 2. Install dependencies
pip install ultralytics onnx onnxruntime-gpu

# 3. Export YOLOv8 → ONNX
yolo export model=yolov8n.pt format=onnx opset=17 dynamic=False

# 4. Build TensorRT INT8 engine
./scripts/build_trt_engine.sh yolov8n.onnx yolov8n_int8.engine

# 5. Run inference node
ros2 run jetson_perception yolo_trt_node \
  --ros-args -p engine_path:=yolov8n_int8.engine \
             -p camera_device:=/dev/video0
```

---

## Benchmarks

| Model | Precision | Resolution | Latency | Throughput |
|---|---|---|---|---|
| YOLOv8n | FP16 | 640×640 | _TBD_ | _TBD_ FPS |
| YOLOv8n | INT8 | 640×640 | _TBD_ | _TBD_ FPS |
| YOLOv8s | FP16 | 640×640 | _TBD_ | _TBD_ FPS |

_Full benchmarks publish after validation run._

---

## Repository Layout

```
jetson-yolov8-tensorrt/
├── src/
│   ├── jetson_perception/    # ROS 2 inference node
│   └── trt_utils/            # engine build, calibration
├── scripts/
│   ├── build_trt_engine.sh
│   └── calibration_dataset.py
├── models/                   # ONNX + TRT engines (gitignored)
├── docs/                     # benchmark notes, JetPack setup
└── README.md
```

---

## Author

**Karthikeya Kollu** — AI Engineer @ TAP Innovations, building toward Robotics AI / Edge AI.
- Portfolio: [karthnode.com](https://karthnode.com)
- LinkedIn: [linkedin.com/in/kollukarthikeya](https://linkedin.com/in/kollukarthikeya)
- Email: imkarthikeyakollu@gmail.com

---

## License

MIT
