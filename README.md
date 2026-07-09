数据集文字描述
无人机图像铁路障碍物检测与铁路及轨道分割数据集

数据1：无人机图像采集的铁路障碍物检测数据集
2000张影像，VOC格式标注，900MB数据量
主要记录以下6类障碍物
person — 人
boulder — 大石头
barrel — 桶
branch — 树枝
jerry can — 油罐
iron rod — 铁棒
数据2：300张左右的铁路分割数据，包括铁路分割和轨道分割，800MB数据量
---

### 🚂 **无人机图像铁路安全多任务数据集**  
（Railway Obstacle Detection & Track Segmentation Dataset from UAV Imagery）

| **项目** | **详细信息** |
|----------|--------------|
| **数据集名称** | 无人机图像铁路障碍物检测与轨道分割数据集 |
| **数据来源** | 无人机航拍（低空视角，高分辨率） |
| **总数据量** | 约 **1.7 GB**（900MB + 800MB） |
| **图像总数** | **约 2,300 张**（2,000 张用于检测 + 300 张用于分割） |
| **空间分辨率** | 高清影像（典型分辨率：1–5 cm/pixel，具体可补充） |
| **拍摄高度** | 低空航拍（50–120 米），覆盖多种光照、天气和地形条件 |
| **适用任务** | 目标检测、语义分割、铁路智能巡检系统开发 |

---![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ba99920fc3de48e48a3e2d9ef0cb9f90.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/bb42c7325c66403485ac1ad490cbf755.png)


## ✅ 数据子集一：铁路障碍物检测数据集

| **属性** | **说明** |
|----------|-----------|
| **图像数量** | **2,000 张** |
| **数据大小** | **900 MB** |
| **标注格式** | **PASCAL VOC 格式**（`.xml` 文件）<br>包含边界框坐标（xmin, ymin, xmax, ymax）和类别标签 |
| **图像格式** | `.jpg` 或 `.png` |
| **标注质量** | 人工精标，无遗漏，边界准确 |
| **目标类别** | 共 **6 类常见铁路入侵障碍物** |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/62f2e9df401847d697cfe832d9ea81ea.png)

### 📋 障碍物类别列表

| 类别 ID | 类别名称（英文） | 类别名称（中文） | 说明 |
|--------|------------------|------------------|------|
| 0 | `person` | 人 | 行人、施工人员等非法进入轨道区域 |
| 1 | `boulder` | 大石头 | 山体滑坡或人为放置的大型石块 |
| 2 | `barrel` | 桶 | 塑料桶或金属桶，可能阻碍列车运行 |
| 3 | `branch` | 树枝 | 倒伏树木或强风刮落的树枝 |
| 4 | `jerry can` | 油罐 | 小型储油罐，常见于野外 |
| 5 | `iron rod` | 铁棒 | 金属杆件，可能造成严重机械损伤 |

> ✅ 支持任务：铁路沿线异物入侵检测、智能巡检报警系统

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a5c3a965cf08473096636ab4c5f9391f.png)

## ✅ 数据子集二：铁路及轨道分割数据集

| **属性** | **说明** |
|----------|-----------|
| **图像数量** | **约 300 张** |
| **数据大小** | **800 MB** |
| **标注类型** | **像素级语义分割掩码（Mask）** |
| **标注内容** | 提供两类分割标签：<br>• **铁路区域分割（Railway Area）**<br>• **轨道线分割（Track Lines）** |
| **掩码格式** | 单通道 `.png` 图像，像素值表示类别 |
| **图像对齐** | 分割图像与原始 RGB 影像严格配准 |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d4fe69a87f0f4136bb1e8b1db5bfbf88.png)
### 📋 分割类别定义

| 类别 ID | 分割任务 | 像素值 | 说明 |
|--------|----------|--------|------|
| 0 | 背景（非铁路区域） | 0 | 土地、植被、建筑等 |
| 1 | 铁路区域（Railway Area） | 1 | 整个铁路路基、道砟、防护带等广义区域 |
| 2 | 轨道线（Track Lines） | 2 | 左右两条钢轨的精确位置（细线状结构） |

> ✅ 支持任务：轨道定位、路径规划、障碍物相对位置判断、数字孪生建模

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0b648735458b460e8464fa34e24de709.png)

### 📁 推荐数据组织结构

```bash
railway_uav_dataset/
├── detection/                    # 障碍物检测数据
│   ├── images/
│   │   └── det_0001.jpg ...
│   └── annotations_voc/
│       └── det_0001.xml ...
│
├── segmentation/                 # 轨道分割数据
│   ├── images/
│   │   └── seg_001.png ...
│   ├── masks_railway/            # 铁路区域掩码
│   │   └── seg_001.png ...
│   └── masks_track/              # 轨道线掩码
│       └── seg_001.png ...
│
└── README.md                     # 数据集说明文件
```

---

### 🎯 支持的AI任务与推荐模型

| **任务类型** | **推荐模型** | **输入/输出** |
|--------------|---------------|----------------|
| **障碍物检测** | YOLOv5/v8, Faster R-CNN, RT-DETR | 输入：RGB 图像<br>输出：6类障碍物边界框 |
| **铁路区域分割** | U-Net, DeepLabV3+, SegFormer | 输入：RGB 图像<br>输出：二分类掩码（铁路 vs 背景） |
| **轨道线精细分割** | LaneNet, SCNN, UNet++ | 输入：RGB 图像<br>输出：轨道中心线或双轨掩码 |
| **多任务联合学习** | Mask R-CNN（检测+实例分割）<br>或自定义多头网络 | 同时输出检测框 + 分割图 |

---

### ✅ 数据集优势总结

| 优势 | 说明 |
|------|------|
| ✅ **真实无人机视角** | 更贴近实际铁路巡检场景，视角多样 |
| ✅ **高分辨率细节丰富** | 可识别小尺寸障碍物（如铁棒、油罐） |
| ✅ **双任务协同支持** | 检测 + 分割，可用于构建完整铁路感知系统 |
| ✅ **高质量人工标注** | 无噪声、无漏标，适合训练高性能模型 |
| ✅ **实用性强** | 直接服务于铁路智能化运维与安全预警 |

---

### 🛠️ 应用场景举例

| 场景 | 技术实现方式 |
|------|----------------|
| **智能巡检无人机** | 实时检测障碍物并标记轨道位置 |
| **铁路安全监控平台** | 自动识别入侵物体并触发报警 |
| **数字孪生铁路系统** | 构建高精度轨道地图与环境模型 |
| **自动驾驶列车感知** | 辅助车载视觉系统理解轨道状态 |
| **灾害后快速评估** | 检测塌方、倒树、异物侵限等情况 |

---

构建一个完整的 **铁路智能巡检AI系统**。以下是针对这两套数据的**完整训练与使用指南**，涵盖从数据预处理、模型选择到部署应用的全流程。

---

## 🚂 一、任务拆解与目标设定

| 数据集 | 任务类型 | 输出形式 | 可用模型 |
|--------|----------|-----------|---------|
| **数据1：2000张障碍物图像（VOC格式）** | 目标检测 | 检测6类入侵物体（人、石头、桶等）的边界框 | YOLOv8, Faster R-CNN, RT-DETR |
| **数据2：300张轨道分割图像** | 语义分割 | 像素级掩码：<br>• 铁路区域<br>• 轨道线位置 | U-Net, DeepLabV3+, SegFormer |

> ✅ **最终目标**：  
> 构建一个系统，输入无人机图像 → 同时输出：
> - 红色框标出障碍物
> - 绿色区域显示铁路范围
> - 黄色线条精确定位轨道

---

## 🔧 二、数据准备与格式转换

### ✅ 步骤1：统一目录结构

```bash
railway_uav_dataset/
├── detection/                    # 障碍物检测
│   ├── images/
│   └── labels_xml/               # VOC .xml 文件
│
├── segmentation/                 # 轨道分割
│   ├── images/
│   ├── masks_railway/            # 铁路区域掩码 (0/1)
│   └── masks_track/              # 轨道线掩码 (0/2)
│
└── data.yaml                     # YOLO 训练配置文件
```

---

### ✅ 步骤2：VOC → YOLO 格式转换（用于检测任务）

编写脚本将 `.xml` 转为 YOLO `.txt` 格式：

```python
# voc_to_yolo.py
import os
import xml.etree.ElementTree as ET

classes = ['person', 'boulder', 'barrel', 'branch', 'jerry can', 'iron rod']

def convert(size, box):
    dw = 1. / size[0]
    dh = 1. / size[1]
    x = (box[0] + box[1]) / 2.0
    y = (box[2] + box[3]) / 2.0
    w = box[1] - box[0]
    h = (box[3] - box[2])
    return (x * dw, y * dh, w * dw, h * dh)

def convert_annotation(xml_file, img_size, txt_dir):
    tree = ET.parse(xml_file)
    root = tree.getroot()

    txt_file = os.path.join(txt_dir, root.find('filename').text.replace('.jpg','.txt'))
    with open(txt_file, 'w') as f:
        for obj in root.findall('object'):
            cls = obj.find('name').text
            if cls in classes:
                cls_id = classes.index(cls)
                xmlbox = obj.find('bndbox')
                b = [float(xmlbox.find(x).text) for x in ['xmin','xmax','ymin','ymax']]
                bb = convert(img_size, b)
                f.write(f"{cls_id} {' '.join([f'{x:.6f}' for x in bb])}\n")

# 示例调用
convert_annotation('det_001.xml', (1920, 1080), './detection/labels_yolo/')
```

> 💡 提示：确保所有图像尺寸一致或在训练时自动缩放

---

### ✅ 步骤3：划分训练/验证集（建议比例 8:2）

| 数据集 | 训练集 | 验证集 |
|-------|--------|--------|
| 检测数据（2000张） | 1600 张 | 400 张 |
| 分割数据（300张） | 240 张 | 60 张 |

---

## 🛠️ 三、模型训练方案

### ✅ 方案A：分别训练两个独立模型（推荐新手）

#### 1. 训练障碍物检测模型（YOLOv8）

```yaml
# data_det.yaml
train: ./detection/images/train
val: ./detection/images/val

nc: 6
names: ['person', 'boulder', 'barrel', 'branch', 'jerry_can', 'iron_rod']
```

```bash
yolo train \
    model=yolov8s.pt \
    data=data_det.yaml \
    epochs=100 \
    imgsz=640 \
    batch=32 \
    name=railway_obstacle_det
```

---

#### 2. 训练轨道分割模型（U-Net 或 SegFormer）

##### 使用 PyTorch + SegFormer 示例：

```python
# segment_train.py
from transformers import SegformerForSemanticSegmentation
import torch

model = SegformerForSemanticSegmentation.from_pretrained(
    "nvidia/segformer-b2-finetuned-ade-512-512",
    num_labels=3,
    id2label={0: "background", 1: "railway", 2: "track"},
    label2id={"background": 0, "railway": 1, "track": 2}
)

# 自定义数据加载器读取图像和双掩码
# 训练代码略（可提供完整脚本）
```

> 📦 推荐库：`segmentation_models_pytorch`, `mmsegmentation`, `HuggingFace Transformers`

---

### ✅ 方案B：多任务联合模型（进阶方案）

设计一个共享主干网络的多头模型：

```
         [Backbone: ResNet50 / ConvNeXt]
                   ↓
      ↘                         ↙
 [Detection Head]       [Segmentation Head]
       ↓                        ↓
  Bounding Boxes        Semantic Masks
```

- **优点**：参数共享，推理更快
- **挑战**：需对齐两组图像（是否重叠？），损失函数设计复杂

> ⚠️ 建议先分别训练，再尝试融合

---

## 🧪 四、模型推理与可视化

### 推理脚本示例（Python）

```python
from ultralytics import YOLO
import cv2
import numpy as np
import torch
from PIL import Image

# 加载模型
det_model = YOLO('runs/detect/railway_obstacle_det/weights/best.pt')
seg_model = torch.hub.load('mateuszbuda/brain-segmentation-pytorch', 'unet',
                           in_channels=3, out_channels=3, init_features=32, pretrained=False)
seg_model.load_state_dict(torch.load('seg_track_best.pth'))
seg_model.eval()

# 推理单张图像
img_path = "test_image.jpg"
img = cv2.imread(img_path)
rgb_img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# 1. 障碍物检测
results = det_model(img)
annotated_img = results[0].plot()  # 包含检测框

# 2. 轨道分割
input_tensor = torch.from_numpy(rgb_img).permute(2,0,1).float().unsqueeze(0) / 255.0
with torch.no_grad():
    mask_pred = seg_model(input_tensor)  # shape: [1, 3, H, W]
    mask = mask_pred.argmax(dim=1).squeeze(0).numpy()  # 0,1,2

# 3. 可视化叠加
mask_railway = (mask == 1)
mask_track = (mask == 2)

annotated_img[mask_railway] = [0, 255, 0]  # 绿色：铁路区域
annotated_img[mask_track] = [0, 255, 255]  # 黄色：轨道线

cv2.imshow("Railway AI Detection", annotated_img)
cv2.waitKey(0)
```

---

## 📊 五、性能评估指标

| 任务 | 指标 | 工具 |
|------|------|------|
| **障碍物检测** | mAP@0.5, Precision, Recall | YOLO 自带评估 |
| **铁路区域分割** | IoU (Jaccard Index), Dice Score | `sklearn.metrics.jaccard_score` |
| **轨道线分割** | F1-Score, Pixel Accuracy | OpenCV + Scikit-image |

```bash
# YOLO 自动评估
yolo val model=best.pt data=data_det.yaml
```

---

## 🚀 六、实际应用场景与部署方式

| 场景 | 部署方式 | 技术栈 |
|------|----------|--------|
| **无人机端实时检测** | 边缘部署（Jetson Nano/TX2） | TensorRT + ONNX + DeepStream |
| **地面监控中心批量分析** | 服务器集群处理历史影像 | Flask API + Redis队列 |
| **移动端巡检APP** | Android/iOS App 内嵌模型 | TFLite / CoreML |
| **数字孪生平台集成** | Web前端可视化 | Three.js + Mapbox + TensorFlow.js |


