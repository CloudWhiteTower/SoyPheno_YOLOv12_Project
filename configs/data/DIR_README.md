# configs/data/

数据集配置文件目录。

存放数据集路径、类别名称和类别数量等信息的 YAML 配置文件。

## 示例文件

- `soybean_pods.yaml` — 大豆荚果数据集配置

## YAML 配置示例

```yaml
# soybean_pods.yaml
path: ../../data
train: processed/train
val: processed/val
test: processed/test

nc: 1  # 类别数量
names:
  0: soybean_pod  # 大豆荚
```

## 说明

- 路径可使用相对路径或绝对路径
- 进行多品种实验时，为每个数据集创建独立的 YAML 文件
