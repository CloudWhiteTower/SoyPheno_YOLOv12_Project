# SoyPheno YOLOv12 Project

基于 YOLOv12 的大豆表型识别项目，针对大豆育种与栽培研究中的表型组学任务，提供高效的自动化检测方案。

## 项目简介

本项目实现了基于 YOLOv12 架构的大豆表型识别系统，包括：
- 大豆荚果检测与计数
- 叶片特征识别
- 病害监测
- 植株构型分析

## 技术架构

- **模型**：YOLOv12 (Attention-Centric 目标检测)
- **核心机制**：区域注意力机制 (Area Attention)、R-ELAN、残差连接
- **特性**：针对大豆生物学特性定制的预处理与增强策略

## 项目结构

```
SoyPheno_YOLOv12_Project/
├── third_party/          # YOLOv12 第三方库
├── data/                 # 数据集目录
│   ├── raw/             # 原始图像
│   ├── processed/       # 预处理后图像
│   └── annotations/     # 标注文件
├── configs/             # 配置文件
│   ├── data/           # 数据集配置
│   ├── models/         # 模型配置
│   └── hyps/           # 超参数配置
├── src/                 # 自定义源代码
│   ├── modules/        # 自定义网络层
│   ├── utils/          # 工具函数
│   └── train_api.py    # 训练脚本
├── runs/                # 训练输出
├── notebooks/           # 实验分析
├── tests/               # 单元测试
└── docs/                # 项目文档
```

## 快速开始

1. **克隆仓库**
   ```bash
   git clone https://github.com/CloudWhiteTower/SoyPheno_YOLOv12_Project.git
   cd SoyPheno_YOLOv12_Project
   ```

2. **安装依赖**
   ```bash
   pip install -r third_party/yolov12/requirements.txt
   ```

3. **训练模型**
   ```bash
   python src/train_api.py --config configs/models/yolov12_soy_v1.yaml
   ```

## 文档

详细的技术报告请参阅 [YOLOv12_大豆表型识别改版_研究报告](docs/YOLOv12_大豆表型识别改版_研究报告.md)

## 参考资料

- [YOLOv12: Attention-Centric Object Detection](https://docs.ultralytics.com/models/yolo12/)
- [sunsmarterjie/yolov12](https://github.com/sunsmarterjie/yolov12)