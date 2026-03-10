# third_party/

第三方依赖目录。

存放项目依赖的外部代码库，以 Git Submodule 方式管理，保持核心业务逻辑与第三方库的解耦。

## 内容

| 目录 | 说明 |
|:---|:---|
| `yolov12/` | 克隆自 [sunsmarterjie/yolov12](https://github.com/sunsmarterjie/yolov12) 的原版仓库 |

## 设计哲学

- 将原版 YOLO 放在 `third_party` 中，可随时通过 `git submodule update` 同步官方 Bug 修复
- 不会覆盖 `src/` 中编写的农业领域特有逻辑
- 实现算法逻辑与业务数据的解耦
