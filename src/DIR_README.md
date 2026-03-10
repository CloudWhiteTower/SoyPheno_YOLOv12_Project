# src/

自定义源代码目录。

存放项目中所有自定义的代码，包括神经网络模块、数据增强工具、可视化工具以及训练脚本。

## 子目录与文件

| 路径 | 说明 |
|:---|:---|
| `modules/` | 自定义神经网络层（如 `SoyEdgeConv`） |
| `utils/` | 工具函数（数据增强、可视化等） |
| `train_api.py` | 调用 ultralytics 接口的训练脚本 |

## 设计原则

- 自定义代码与 `third_party/` 中的原版 YOLO 代码解耦
- 农业领域特有逻辑集中管理，便于维护和复用
- 通过继承 ultralytics 的 `DetectionTrainer` 等类实现扩展
