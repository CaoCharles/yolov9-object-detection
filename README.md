# YOLOv9 物件偵測專案

基於 [YOLOv9](https://github.com/WongKinYiu/yolov9) 的物件偵測專案，包含完整的 Python 推論程式碼和靜態 Demo 網頁。

## 🌐 線上 Demo

👉 **[https://caocharles.github.io/yolov9-object-detection/demo/](https://caocharles.github.io/yolov9-object-detection/demo/)**

## 📁 專案結構

```
yolov9-object-detection/
├── demo/                    # 靜態展示網頁
│   ├── index.html          # Demo 首頁
│   ├── history.html        # YOLO 發展歷程
│   ├── images/             # 偵測結果圖片
│   └── videos/             # 偵測影片
├── yolov9/                  # YOLOv9 原始碼
│   ├── models/             # 模型定義
│   ├── utils/              # 工具函數
│   └── detect.py           # 偵測腳本
├── weights/                 # 模型權重
│   └── yolov9-c-converted.pt
├── detect_images.py         # 圖片偵測腳本
└── detect_video.py          # 影片偵測腳本
```

## 🚀 快速開始

### 環境需求
- Python 3.9+
- PyTorch 2.0+
- Apple M1/M2 (MPS) 或 NVIDIA GPU (CUDA)

### 安裝

```bash
# 建立虛擬環境
python -m venv .venv
source .venv/bin/activate

# 安裝依賴
pip install torch torchvision
pip install opencv-python pillow pyyaml tqdm pandas seaborn
```

### 執行偵測

#### 圖片偵測
```bash
python detect_images.py
```

#### 影片偵測
```bash
python detect_video.py
```

## 📊 技術規格

| 項目 | 規格 |
|------|------|
| 模型 | YOLOv9-C (25.3M 參數) |
| 類別 | COCO 80 類別 |
| 推論速度 | ~167ms/frame (Apple M1 MPS) |
| 輸入尺寸 | 640×640 |

## 📚 YOLO 發展歷程

查看 [YOLO 發展歷程頁面](https://caocharles.github.io/yolov9-object-detection/demo/history.html) 了解 YOLOv1 到 YOLOv11 的演進。

### YOLOv9 核心創新
- **PGI (Programmable Gradient Information)**: 可程式化梯度資訊
- **GELAN 架構**: 廣義高效層聚合網路
- **資訊瓶頸解決**: 減少深度網路中的資訊損失

## 📄 授權

MIT License

## 🙏 致謝

- [YOLOv9 Official Repository](https://github.com/WongKinYiu/yolov9)
- [Chien-Yao Wang](https://github.com/WongKinYiu) - YOLOv9 作者
