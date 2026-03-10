# .gitignore 规则说明

本文档详细说明了 `SoyPheno_YOLOv12_Project` 中 `.gitignore` 文件的各项规则，帮助协作者理解哪些文件被排除在版本控制之外及其原因。

---

## 1. Python 缓存与构建产物

| 规则 | 说明 |
|:---|:---|
| `__pycache__/` | Python 字节码缓存目录，运行时自动生成 |
| `*.py[cod]` | `.pyc`、`.pyo`、`.pyd` 编译文件 |
| `*$py.class` | Jython 编译产物 |
| `*.so` | C 扩展编译的共享库 |
| `*.egg-info/`、`*.egg` | setuptools 打包产物 |
| `dist/`、`build/`、`*.whl` | pip/setuptools 构建输出 |

> **原因：** 这些文件均可由源码重新生成，入库会导致平台差异冲突且增大仓库体积。

---

## 2. 虚拟环境

| 规则 | 说明 |
|:---|:---|
| `.venv/`、`venv/`、`env/`、`ENV/` | 常见的 Python 虚拟环境目录名 |

> **原因：** 虚拟环境包含大量第三方库二进制文件（通常数百 MB），应通过 `requirements.txt` 或 `pyproject.toml` 重建。

---

## 3. 数据集

| 规则 | 说明 |
|:---|:---|
| `data/raw/` | 原始大豆图像（田间拍摄、实验室采集） |
| `data/processed/` | 预处理后的图像（缩放、归一化、裁剪） |
| `data/annotations/` | YOLO 格式标注文件（`.txt`） |
| `!data/*/DIR_README.md` | **保留**各子目录的说明文件，确保目录结构不丢失 |

> **原因：** 数据集通常数 GB 甚至数十 GB，不适合直接存入 Git。建议：
> - 小型数据集：使用 [Git LFS](https://git-lfs.github.com/) 管理
> - 大型数据集：存储在云盘（Google Drive / 百度网盘）或数据版本管理工具（[DVC](https://dvc.org/)）中，仓库只保留下载脚本或 DVC 配置

---

## 4. 训练输出

| 规则 | 说明 |
|:---|:---|
| `runs/` | ultralytics 默认的训练结果输出目录（权重、TensorBoard 日志、PR 曲线等） |
| `!runs/DIR_README.md` | 保留目录说明文件 |
| `*.pt`、`*.pth` | PyTorch 模型权重文件 |
| `*.onnx` | ONNX 导出模型 |
| `*.engine` | TensorRT 引擎文件 |
| `*.torchscript` | TorchScript 序列化模型 |

> **原因：** 模型权重文件单个可达数百 MB，且可通过重新训练复现。重要的最终权重建议发布到 GitHub Releases 或使用 Git LFS。

---

## 5. 第三方依赖

| 规则 | 说明 |
|:---|:---|
| `third_party/yolov12/` | 克隆的原版 [sunsmarterjie/yolov12](https://github.com/sunsmarterjie/yolov12) 仓库 |
| `!third_party/yolov12/DIR_README.md` | 保留目录说明 |

> **原因：** 原版仓库已有独立的 GitHub 地址，不应重复入库。推荐改用 Git Submodule 管理：
> ```bash
> git submodule add https://github.com/sunsmarterjie/yolov12.git third_party/yolov12
> ```

---

## 6. Jupyter Notebook

| 规则 | 说明 |
|:---|:---|
| `.ipynb_checkpoints/` | Jupyter 自动保存的检查点 |
| `*.ipynb_metadata/` | Notebook 元数据缓存 |

---

## 7. IDE / 编辑器

| 规则 | 说明 |
|:---|:---|
| `.vscode/` | VS Code 工作区配置 |
| `.idea/` | JetBrains（PyCharm）项目配置 |
| `*.swp`、`*.swo`、`*~` | Vim 临时文件 |
| `.DS_Store` | macOS Finder 元数据 |
| `Thumbs.db` | Windows 缩略图缓存 |

---

## 8. 系统 / 杂项

| 规则 | 说明 |
|:---|:---|
| `*.log` | 日志文件 |
| `*.tmp`、`*.bak` | 临时文件和备份 |
| `*.cache` | 缓存文件 |
| `wandb/` | Weights & Biases 实验追踪本地缓存 |
| `mlruns/` | MLflow 实验记录 |
| `lightning_logs/` | PyTorch Lightning 日志 |

---

## 如何添加特例

如果某个被忽略的文件确实需要入库（例如一个小型示例数据集），可以使用 `!` 前缀取消忽略：

```gitignore
# 保留一个示例图片用于 README 展示
!data/raw/example_pod.jpg
```

或者使用 `git add -f <file>` 强制添加。
