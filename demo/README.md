# YOLOv9 物件偵測 Demo

基於 [YOLOv9](https://github.com/WongKinYiu/yolov9) 的物件偵測展示網頁。

## 功能

- 🎬 **影片偵測**：即時物件偵測展示，支援同步播放
- 🔍 **圖片對比**：原始圖片 vs 偵測結果並排對比
- 📊 **效能資訊**：顯示推論時間與模型參數

## 技術規格

| 項目 | 規格 |
|------|------|
| 模型 | YOLOv9-C (25.3M 參數) |
| 類別 | COCO 80 類別 |
| 推論速度 | ~167ms/frame (Apple M1 MPS) |

## 線上預覽

👉 [https://caocharles.github.io/yolov9-object-detection/](https://caocharles.github.io/yolov9-object-detection/)

## 本地執行

```bash
python -m http.server 8080
# 開啟 http://localhost:8080
```

## 授權

MIT License
