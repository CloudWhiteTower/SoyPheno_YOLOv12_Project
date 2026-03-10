# src/modules/

自定义神经网络层模块目录。

存放针对大豆表型识别任务设计的自定义神经网络层和模块。

## 示例文件

- `custom_layers.py` — 自定义神经网络层（如增强边缘特征的 `SoyEdgeConv`）

## 模块注册流程

定义新模块后，需要在 YOLOv12 的核心代码中注册：

1. 在 `third_party/yolov12/ultralytics/nn/modules/__init__.py` 中添加导入
2. 在 `third_party/yolov12/ultralytics/nn/tasks.py` 的 `parse_model()` 中添加处理逻辑

```python
if m is SoyEdgeConv:
    c1, c2 = ch[f], args
    args = [c1, c2, *args[1:]]
```
