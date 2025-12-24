# Real-Time Object Detection Web App - AI Coding Agent Instructions

## Architecture Overview
This is a Next.js React application that performs real-time object detection using YOLO models running in the browser via ONNX Runtime Web. The app captures webcam feed, preprocesses frames, runs inference on pre-trained ONNX models, and renders bounding boxes with class labels on a canvas overlay.

Key components:
- `pages/index.tsx`: Main page rendering the Yolo component
- `components/models/Yolo.tsx`: Manages model selection, resolution, and inference session; defines preprocess/postprocess functions
- `components/ObjectDetectionCamera.tsx`: Handles webcam capture, canvas overlay, live detection loop, and UI controls
- `utils/runModel.ts`: ONNX session creation and inference execution
- `data/yolo_classes.ts`: COCO dataset class names (80 classes)
- `models/`: Directory containing pre-converted ONNX model files

## Model Integration Pattern
Models are stored as ONNX files in `/models`. Each model has specific input resolution and output format requiring custom postprocessing.

To add a new model:
1. Place ONNX file in `/models` (ensure optimized for WebAssembly)
2. Add entry to `RES_TO_MODEL` array in `Yolo.tsx`: `[[width, height], 'filename.onnx']`
3. Implement postprocess function if output format differs (see existing `postprocessYolov7`, `postprocessYolov10`, etc.)
4. Add mapping in `postprocessMap` object

Example: `RES_TO_MODEL` entry for YOLOv7 640x640: `[[640, 640], 'yolov7-tiny_640x640.onnx']`

## Preprocessing/Postprocessing Flow
- **Preprocess**: Resize canvas to model resolution, extract RGB channels, normalize to [0,1], create Tensor [1, 3, H, W]
- **Postprocess**: Parse model outputs (varies by YOLO version), apply confidence threshold (0.25), non-maximum suppression (IoU 0.4), scale boxes to canvas, draw rectangles/labels

YOLO version differences:
- YOLOv7: Output [det_num, 7] - [batch_id, x0, y0, x1, y1, class_id, score]
- YOLOv10/v11/v12: Output [1, features, anchors] - decoded boxes with class scores

## Webcam and Canvas Handling
- Webcam feed mirrored for user-facing camera
- Canvas overlay positioned absolutely over video element
- Live detection uses `requestAnimationFrame` loop
- Handles tab visibility changes to pause detection
- Supports camera switching (user/environment facing)

## Performance Metrics
Displayed metrics include:
- Model inference time (ONNX run duration)
- Total time (preprocess + inference + postprocess + render)
- FPS calculations for model and total pipeline
- Overhead time = total - inference

## Development Workflow
- `npm run dev`: Start development server
- `npm run build`: Build for production
- Models loaded from `/_next/static/chunks/pages/` (Next.js static assets)

## Model Conversion
For adding new YOLO models from PyTorch:
1. Use `convert_pt_to_onnx/main.py` with ultralytics library
2. Export with `format="onnx", simplify=True, dynamic=True`
3. Optimize for WebAssembly using `onnxruntime.tools.convert_onnx_models_to_ort`

## Key Files for Understanding
- `components/models/Yolo.tsx`: Model management and tensor processing
- `components/ObjectDetectionCamera.tsx`: UI and detection loop
- `utils/runModel.ts`: ONNX inference utilities
- `README.md`: Setup and deployment instructions