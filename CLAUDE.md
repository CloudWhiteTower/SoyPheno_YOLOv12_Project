# CLAUDE.md - 项目规范

本文件定义了 SoyPheno YOLOv12 项目的开发规范，Claude Code 会自动遵守。

## 项目概述

基于 YOLOv12 的大豆表型识别项目，用于检测大豆荚果（pod）。

## 代码规范

### Python
- 使用 **snake_case** 命名变量和函数
- 类名使用 **PascalCase**
- 常量使用 **UPPER_SNAKE_CASE**
- 所有函数必须添加类型注解
- 禁用 `print`，使用 `logging` 模块

### Git 提交
- 提交信息使用中文，简洁明了
- 不要提交大型二进制文件、模型权重、数据集
- 保持 `.gitignore` 及时更新

## 目录规范

| 目录 | 用途 |
|------|------|
| `src/` | 项目源代码（长期使用的模块） |
| `tools/` | 一次性小工具（已加入 .gitignore） |
| `configs/` | 配置文件 |
| `data/` | 数据集目录 |
| `third_party/` | 第三方依赖 |

## 数据处理

- 原始数据放在 `data/raw/`
- 处理后数据放在 `data/processed/`
- 标注文件放在 `data/annotations/`
- YOLO 格式输出到 `data/images/` 和 `data/labels/`
- **原始数据集（如 PodSegDataset）转换为 YOLO 格式后，仍以原文件夹形式存放于 `data/annotations/` 下**

## 训练相关

- 训练输出（权重、日志、曲线）放在 `runs/`
- 模型权重文件 `.pt/.pth` 不提交到仓库

## 环境规范

### Conda 环境

- **环境名称**: `yolov12`
- **Python 版本**: 3.11
- **依赖文件**: `third_party/yolov12/requirements_macOS.txt`

### 环境使用要求

1. **所有 Python 代码必须使用 `yolov12` 环境运行**
2. 使用 `conda activate yolov12` 激活环境
3. 或使用 `conda run -n yolov12 python <script>.py`

### 库管理

1. 安装新库前，必须确认与现有依赖的兼容性
2. **如遇到库版本不兼容，必须立即向用户报告**
3. 新增依赖建议写入 `third_party/yolov12/requirements_macOS.txt`
4. 禁止在系统默认环境或其他 conda 环境中安装项目依赖
