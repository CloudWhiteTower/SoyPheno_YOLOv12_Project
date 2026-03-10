# **大豆表型识别任务中的 YOLOv12 架构深度定制与工程化实现研究报告**

在大豆（*Glycine max*）育种与栽培研究中，表型组学（Phenomics）已成为连接基因组学与田间生产的关键桥梁。传统的人工表型测量方式不仅耗时费力，且由于主观偏差难以在大规模育种群中实现高通量的数据采集 1。随着计算机视觉技术的演进，以 YOLO（You Only Look Once）系列为代表的深度学习模型为大豆株高、荚数、叶片特征及病害检测提供了高效的自动化方案 3。2025 年初发布的 YOLOv12 模型，通过引入以注意力机制为核心（Attention-Centric）的架构，在保持实时推理速度的同时，显著提升了对复杂背景下目标的捕捉能力 5。本报告旨在针对大豆表型识别任务，详细探讨 YOLOv12 的模型改版步骤、工程结构设计及生物学背景下的优化策略。

## **第一部分：大豆表型识别任务的需求分析与生物学背景**

在启动任何基于 YOLOv12 的大豆表型识别项目之前，必须明确任务的具体目标与数据约束。大豆的生物学特性决定了其图像数据具有极高的复杂性，包括重叠遮挡、背景干扰以及随生长周期变化的视觉特征 4。

### **任务目标的精准定位**

大豆表型分析通常分为以下几类核心任务，每种任务对模型架构的需求各有侧重：

1. **产量潜力预测（Pod/Seed Counting）：** 侧重于单株荚数和荚内粒数的自动统计。此任务的挑战在于大豆荚果通常呈簇状分布，且成熟期荚果颜色与干枯的茎叶及土壤背景高度相似 4。  
2. **抗逆性与病害监测：** 侧重于叶片形状、纹理及坏死斑点的识别。叶片作为大豆主要的营养器官，其形态变化（如 foliate sequence）是植株发育阶段的重要指示器 9。  
3. **品种分类与遗传鉴定：** 通过种子颜色、形状、种脐特征或叶片形态差异进行品种区分 10。  
4. **植株构型分析：** 涉及株高、分枝角度、节间长度及茎秆细度等参数的测量，这些参数直接影响大豆的耐密性和抗倒伏能力 12。

### **现有数据集的评估标准**

在进行模型改版前，需要对数据集进行多维度评估，以决定是否需要引入特定的增强模块或多尺度特征融合策略。

| 评估指标 | 对模型改版的影响 | 针对大豆任务的建议 |
| :---- | :---- | :---- |
| **图像分辨率** | 影响小目标（如早期幼荚或种子）的检测精度。 | 建议至少 640x640，精细表型建议 1280x1280。 |
| **标注类型** | 决定了任务模式（检测、分割或关键点检测）。 | 荚果统计建议采用实例分割以处理重叠遮挡 2。 |
| **背景复杂度** | 田间环境下的土壤、杂草、光影变化会产生大量负样本。 | 引入背景过滤或深度信息辅助（如深度相机） 15。 |
| **数据平衡度** | 罕见病害或特定生长阶段的图像可能较少。 | 采用类别加权损失函数或数据增强（Mosaic, MixUp） 16。 |

## **第二部分：YOLOv12 核心架构的生物学解读与适配性**

YOLOv12 的架构设计代表了从纯卷积神经网络（CNN）向注意力驱动架构的转型 5。这种转变对于大豆表型识别具有重要的生物学适配意义。

### **区域注意力机制（Area Attention）的优势**

大豆植株具有复杂的分层结构，叶片、茎秆和荚果在空间上呈现高度的相关性。传统的自注意力机制在大尺寸特征图上计算成本极高，而 YOLOv12 引入的区域注意力机制通过将特征图划分为等大小的区域（通常为 4 个）并分别处理，极大地降低了计算复杂度，同时保留了捕捉长程依赖的能力 5。

在识别分布在大豆主茎不同节位上的荚果时，这种机制能够帮助模型理解荚果与茎节点之间的解剖学联系，从而在复杂的背景干扰下准确定位目标 3。

### **R-ELAN 与残差连接**

为了应对大规模注意力模型的优化挑战，YOLOv12 采用了残差高效层聚合网络（R-ELAN） 5。在大豆图像中，特征从底层的纹理（如荚果上的毛茸）到高层的语义（如完整的植株构型）需要高效的流动。R-ELAN 通过块级残差连接和缩放因子，确保了深层模型在处理高分辨率大豆图像时的训练稳定性 5。

### **位置感知器（Position Perceiver）**

YOLOv12 舍弃了传统的显式位置编码，改用 7x7 分开卷积（Separable Convolutions）作为位置感知器 18。对于大豆这种具有明显生长方向和空间层次的作物，位置感知器能够隐式捕捉目标的相对空间分布。例如，底部的荚果通常比顶部的荚果发育更早、体积更大，这种空间规律可以通过位置感知器被模型学习，增强识别的鲁棒性 19。

## **第三部分：YOLOv12 模型改版的标准步骤**

针对特定的大豆表型识别任务（如极小种子检测或重叠荚果分割），用户需要对 YOLOv12 进行深度改版。以下是基于专家实践的标准操作流程。

### **第一步：环境搭建与基准测试**

在进行任何修改前，必须确保基础环境的稳定性，并运行基准测试。

1. **仓库克隆与依赖安装：** 建议使用 sunsmarterjie/yolov12 仓库，该版本被认为在内存管理和训练稳定性上优于早期版本 21。  
   Bash  
   git clone https://github.com/sunsmarterjie/yolov12.git  
   pip install \-r requirements.txt  
   pip install flash-attn \--no-build-isolation  \# 若显卡支持 FlashAttention \[5, 22\]

2. **硬件校验：** 为了发挥 YOLOv12 的注意力加速优势，建议使用 Turing 架构及以上的 NVIDIA GPU（如 T4, RTX 30/40 系列） 5。

### **第二步：自定义模块的定义与注册**

假设需要在大豆荚果检测中引入一种增强边缘特征的卷积模块。

1. **模块编写：** 在 ultralytics/nn/modules/block.py 中定义新的类（如 SoyEdgeConv）。  
2. **包级暴露：** 在 ultralytics/nn/modules/\_\_init\_\_.py 中添加导入语句，使模块可被外界调用 23。  
3. **解析逻辑修改：** 核心步骤是在 ultralytics/nn/tasks.py 的 parse\_model() 函数中添加对新模块的处理逻辑 23。  
   Python  
   if m is SoyEdgeConv:  
       c1, c2 \= ch\[f\], args  
       args \= \[c1, c2, \*args\[1:\]\]

### **第三步：模型配置 YAML 的定制**

通过修改 YAML 文件来重构 backbone 或 head。对于大豆这种密集目标任务，可以增加高分辨率检测头（P2 层）来提升小目标的捕捉能力 23。

YAML

\# yolov12\_soybean\_custom.yaml  
nc: 1  \# 目标类别：如大豆荚  
backbone:  
  \- \[\-1, 1, Conv, \]  \# 下采样  
  \- \[\-1, 1, AreaAttention, \] \# YOLOv12 核心注意力层   
  \-\] \# 自定义改版层  
head:  
  \-\]

### **第四步：训练器与损失函数的优化**

大豆表型识别中常遇到正负样本极度不平衡的情况。

1. **损失函数修改：** 可以在 DetectionModel 中重写 init\_criterion 方法，引入 Focal Loss 或改进的 IoU 损失（如 MPDIoU） 16。  
2. **训练器扩展：** 通过继承 DetectionTrainer，自定义 get\_model 方法来加载改版后的模型结构 24。

## **第四部分：工程结构设计与代码组织策略**

在深度学习研究中，良好的工程结构是项目可复现性和可扩展性的基础。针对大豆表型任务，建议采用以下分层结构，将原版 YOLO 代码作为第三方依赖（Submodule），以保持核心业务逻辑的独立性。

### **推荐的文件夹结构**

SoyPheno\_YOLOv12\_Project/ ├── third\_party/ │ └── yolov12/ \# 存放克隆下来的原版 yolov12 仓库 21 │ ├── ultralytics/ \# 核心算法库 │ ├── requirements.txt │ └── setup.py ├── data/ │ ├── raw/ \# 原始大豆图像（未处理） │ ├── processed/ \# 预处理后的图像（缩放、归一化） 11 │ └── annotations/ \# 标注文件（YOLO 格式.txt） 26 ├── configs/ \# 配置文件中心 │ ├── data/ │ │ └── soybean\_pods.yaml \# 数据集路径、类别信息 26 │ ├── models/ │ │ └── yolov12\_soy\_v1.yaml\# 改版后的模型架构 │ └── hyps/ │ └── soybean\_hyp.yaml \# 针对大豆优化的超参数（学习率、权重衰减） 27 ├── src/ \# 自定义源代码 │ ├── modules/ │ │ └── custom\_layers.py \# 自定义神经网络层 │ ├── utils/ │ │ ├── augmentation.py \# 针对大豆背景的增强逻辑 20 │ │ └── visualization.py \# 表型特征可视化工具 │ └── train\_api.py \# 调用 ultralytics 接口的训练脚本 28 ├── runs/ \# 训练结果输出（模型权重、日志、曲线） 29 ├── notebooks/ \# 实验分析、数据分布探索 ├── tests/ \# 单元测试 └── manage.py \# 项目入口脚本（训练、验证、导出）

### **设计哲学与协作优势**

1. **解耦核心架构：** 将原版 YOLO 放在 third\_party 中，意味着你可以随时通过 git submodule update 同步官方的 Bug 修复，而不会覆盖你在 src 中编写的农业领域特有逻辑。  
2. **配置驱动：** 所有路径和超参数均通过 YAML 管理。在进行多品种大豆实验时，只需更换 configs/data/\*.yaml 即可，无需改动代码 30。  
3. **结果追溯：** runs/ 目录按照时间戳或实验名称自动分类。在大豆育种的长周期实验中，能够快速对比不同版本（如 YOLOv12n vs YOLOv12s）的表型识别表现 29。

## **第五部分：大豆图像预处理与特征提取的深度指导**

大豆表型识别的成功不仅取决于模型，更取决于如何针对生物学特性处理输入数据。

### **生物学驱动的预处理技术**

1. **背景分离与降噪：** 在田间拍摄的大豆图像往往包含复杂的杂草和土壤。研究表明，利用深度信息进行背景裁剪，或者在实验室内使用单色背景（如黑色或白色背景布），可以显著降低模型的误检率 15。  
2. **归一化与尺度对齐：** 大豆叶片在不同光照下呈现的绿色饱和度不同。建议使用 Z-Score 归一化或直方图均衡化来抵消天气变化带来的颜色偏移 11。  
3. **数据增强的农业逻辑：**  
   * **Mosaic 增强：** 对于荚果统计任务极其有效，它通过拼接四张大豆植株局部图，强制模型学习在拥挤场景下的特征提取 28。  
   * **镜像与翻转：** 模拟从不同角度观察大豆植株的情景 20。  
   * **盐胡椒噪声：** 模拟田间拍摄时的粉尘干扰和传感器热噪声 20。

### **表型特征提取的深度解析**

YOLOv12 的骨干网络负责提取多尺度的表型特征。对于大豆而言，不同层级的特征具有明确的生物学含义：

* **浅层特征（Texture/Color）：** 捕捉荚果上的毛茸细节、叶脉纹理。这些特征对于病害识别和种子质量评估至关重要 11。  
* **中层特征（Shape/Geometry）：** 捕捉叶片形状（卵圆形、披针形）、荚果的弧度以及茎秆的分枝角度 9。  
* **深层特征（Context/Global）：** 捕捉植株的整体构型。在进行株高预测和产量预估时，模型需要理解植株在整个图像空间中的尺度关系 4。

## **第六部分：模型训练、优化与评估指标**

在大豆任务中，单纯的平均精度（mAP）有时不足以衡量模型的实用性。

### **超参数调整策略**

针对 YOLOv12 的注意力架构，超参数的设定需要更加精细。

| 参数 | 建议取值 | 针对大豆任务的考量 |
| :---- | :---- | :---- |
| **Learning Rate (lr0)** | 0.01 \- 0.001 | 注意力机制对初始学习率较敏感，建议配合余弦退火衰减。 |
| **Image Size (imgsz)** | 640 或 1280 | 检测极小目标（如大豆蚜虫或早花）时应提高分辨率。 |
| **Batch Size** | 16 \- 32 | 受显存 FlashAttention 优化影响，建议根据 GPU 容量最大化设置。 |
| **Mixed Precision (AMP)** | True | 在不显著降低精度的前提下，加快大豆大规模图像集的处理速度。 |
| **EMA (Exponential Moving Average)** | True | 提高大豆模型在不同生长阶段（VE 到 R8）图像上的泛化能力。 |

### **评估指标的选择与意义**

1. **mAP@50/50:95：** 标准的对象识别指标，用于评估定位荚果或叶片的整体准确度 5。  
2. **F1 Score：** 权衡查全率（Recall）和查准率（Precision）。在大豆病害预警中，查全率尤为重要，以避免遗漏潜在的爆发源 28。  
3. ![][image1] **系数（决定系数）：** 在单株荚数或种子计数任务中，计算算法自动计数与人工计数的统计学相关性。研究显示，优化后的 YOLO 系列模型在此项指标上可达 0.93-0.99 1。  
4. **RMSE（均方根误差）：** 衡量表型参数（如荚果长度、株高）测量值与真实值之间的偏差 1。

## **第七部分：大豆表型组学的最新科研趋势**

模型改版不应闭门造车，引用最新的科研趋势可以为 YOLOv12 的优化提供灵感。

### **1\. 跨尺度表型提取**

最新的研究（如 PodNet）不仅关注宏观的荚果检测，还通过轻量化的 YOLOv8-nano 架构在边缘设备上实现了实时的田间识别 2。YOLOv12 的 Nano 版本凭借其注意力机制，在类似任务中预期能获得更高的长程相关性捕捉精度。

### **2\. 多视图与三维重建**

由于大豆植株的遮挡极其严重，单视图检测往往会低估荚果数量。目前的主流趋势是利用 YOLO 模型结合多视图融合技术或 3D 点云（如 PVSegNet），从多个角度构建三维植株模型，从而获得更精确的体积和产量参数 13。

### **3\. 弱监督与自监督学习**

大规模标注大豆图像是一项艰巨的任务。利用 SAM（Segment Anything Model）辅助标注，或者通过 LightlyTrain 框架对大量无标签的大豆田间图像进行预训练，正逐渐成为提升模型鲁棒性的标准做法 2。

## **第八部分：结论与下一步行动计划**

YOLOv12 为大豆表型识别提供了一个强大的注意力增强基座。通过合理的工程结构设计和针对生物学特性的模型改版，研究人员能够实现从粗放式监测向精准化育种的转变。

### **改版工作总结**

* **架构优势：** 利用区域注意力处理大豆复杂的植株层次，通过 R-ELAN 确保大规模数据训练的稳定性 5。  
* **工程保障：** 采用 Submodule 方式组织代码，实现算法逻辑与业务数据的解耦。  
* **性能提升：** 结合农业特定的数据增强和损失函数优化，提升在极端田间环境下的泛化能力 16。

### **推进建议**

1. **数据治理：** 优先建立包含不同光照、不同品种（分枝型 vs. 单干型）的混合数据集。  
2. **模块验证：** 先在 YOLOv12-N 上进行快速原型验证，确定改版模块有效后再迁移至 S 或 M 版本以追求更高精度 22。  
3. **端侧部署：** 考虑将训练好的模型导出为 TensorRT 或 ONNX 格式，集成到嵌入式表型采集车或无人机系统中，实现高通量的实时监测 21。

大豆表型识别的未来在于算法与生物学的深度融合。作为专家，我们将持续关注 YOLOv12 在农业视觉领域的性能边界，致力于将最前沿的深度学习技术转化为实实在在的农业生产力提升方案。

#### **引用的著作**

1. High-Precision Automated Soybean Phenotypic Feature Extraction Based on Deep Learning and Computer Vision \- MDPI, 访问时间为 三月 9, 2026， [https://www.mdpi.com/2223-7747/13/18/2613](https://www.mdpi.com/2223-7747/13/18/2613)  
2. PodNet: a deep learning breakthrough for real-time soybean pod detection in the field, 访问时间为 三月 9, 2026， [https://www.eurekalert.org/news-releases/1099050](https://www.eurekalert.org/news-releases/1099050)  
3. SoyCountNet: a deep learning framework for counting and locating soybean seeds in field environment \- ResearchGate, 访问时间为 三月 9, 2026， [https://www.researchgate.net/publication/401212072\_SoyCountNet\_a\_deep\_learning\_framework\_for\_counting\_and\_locating\_soybean\_seeds\_in\_field\_environment](https://www.researchgate.net/publication/401212072_SoyCountNet_a_deep_learning_framework_for_counting_and_locating_soybean_seeds_in_field_environment)  
4. SmartPod: An Automated Framework for High-Precision Soybean Pod Counting in Field Phenotyping \- MDPI, 访问时间为 三月 9, 2026， [https://www.mdpi.com/2073-4395/15/4/791](https://www.mdpi.com/2073-4395/15/4/791)  
5. YOLO12: Attention-Centric Object Detection \- Ultralytics YOLO Docs, 访问时间为 三月 9, 2026， [https://docs.ultralytics.com/models/yolo12/](https://docs.ultralytics.com/models/yolo12/)  
6. YOLOv12: The Future of Real-Time Object Detection with Attention Mechanisms \- Medium, 访问时间为 三月 9, 2026， [https://medium.com/@fahey\_james/yolov12-the-future-of-real-time-object-detection-with-attention-mechanisms-df6d910722e7](https://medium.com/@fahey_james/yolov12-the-future-of-real-time-object-detection-with-attention-mechanisms-df6d910722e7)  
7. A Soybean Pod Accuracy Detection and Counting Model Based on Improved YOLOv8, 访问时间为 三月 9, 2026， [https://www.mdpi.com/2077-0472/15/6/617](https://www.mdpi.com/2077-0472/15/6/617)  
8. Soybean Yield Preharvest Prediction Based on Bean Pods and Leaves Image Recognition Using Deep Learning Neural Network Combined With GRNN \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC8792930/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8792930/)  
9. Comparative analysis of adaptive and general labeling methods for soybean leaf detection, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC12206733/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12206733/)  
10. Automatic Evaluation of Soybean Seed Traits Using RGB Image Data and a Python Algorithm \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC10490075/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10490075/)  
11. Optimized Deep Learning Model for Soybean Leaf Classification in Complex Field Environments \- 한국작물학회지, 访问时间为 三月 9, 2026， [https://www.cropbio.or.kr/articles/xml/evQJ/](https://www.cropbio.or.kr/articles/xml/evQJ/)  
12. Automatic and Accurate Acquisition of Stem-Related Phenotypes of Mature Soybean Based on Deep Learning and Directed Search Algorithms \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC9310015/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9310015/)  
13. Automated Phenotypic Analysis of Mature Soybean Using Multi-View Stereo 3D Reconstruction and Point Cloud Segmentation \- MDPI, 访问时间为 三月 9, 2026， [https://www.mdpi.com/2077-0472/15/2/175](https://www.mdpi.com/2077-0472/15/2/175)  
14. A Leaf-Level Dataset for Soybean–Cotton Detection and Segmentation \- arXiv, 访问时间为 三月 9, 2026， [https://arxiv.org/html/2503.01605v1](https://arxiv.org/html/2503.01605v1)  
15. Soybean Pod and Seed Counting in Both Outdoor Fields and Indoor Laboratories Using Unions of Deep Neural Networks | Request PDF \- ResearchGate, 访问时间为 三月 9, 2026， [https://www.researchgate.net/publication/392122422\_Soybean\_Pod\_and\_Seed\_Counting\_in\_Both\_Outdoor\_Fields\_and\_Indoor\_Laboratories\_Using\_Unions\_of\_Deep\_Neural\_Networks](https://www.researchgate.net/publication/392122422_Soybean_Pod_and_Seed_Counting_in_Both_Outdoor_Fields_and_Indoor_Laboratories_Using_Unions_of_Deep_Neural_Networks)  
16. models/yolo12/ · ultralytics · Discussion \#19360 \- GitHub, 访问时间为 三月 9, 2026， [https://github.com/orgs/ultralytics/discussions/19360](https://github.com/orgs/ultralytics/discussions/19360)  
17. Custom Training Pipeline for Object Detection Models \- Towards Data Science, 访问时间为 三月 9, 2026， [https://towardsdatascience.com/custom-training-pipeline-for-object-detection-models/](https://towardsdatascience.com/custom-training-pipeline-for-object-detection-models/)  
18. YOLOv12: A Breakdown of the Key Architectural Features \- arXiv, 访问时间为 三月 9, 2026， [https://arxiv.org/html/2502.14740v1](https://arxiv.org/html/2502.14740v1)  
19. DLML-PC: an automated deep learning and metric learning approach for precise soybean pod classification and counting in intact plants \- Frontiers, 访问时间为 三月 9, 2026， [https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2025.1583526/full](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2025.1583526/full)  
20. DLML-PC: an automated deep learning and metric learning ..., 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC12319039/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12319039/)  
21. sunsmarterjie/yolov12: \[NeurIPS 2025\] YOLOv12: Attention ... \- GitHub, 访问时间为 三月 9, 2026， [https://github.com/sunsmarterjie/yolov12](https://github.com/sunsmarterjie/yolov12)  
22. train-yolov12-object-detection-model.ipynb \- GitHub, 访问时间为 三月 9, 2026， [https://github.com/roboflow/notebooks/blob/main/notebooks/train-yolov12-object-detection-model.ipynb](https://github.com/roboflow/notebooks/blob/main/notebooks/train-yolov12-object-detection-model.ipynb)  
23. Model YAML Configuration Guide \- Ultralytics YOLO Docs, 访问时间为 三月 9, 2026， [https://docs.ultralytics.com/guides/model-yaml-config/](https://docs.ultralytics.com/guides/model-yaml-config/)  
24. Advanced Customization \- Ultralytics YOLO Docs, 访问时间为 三月 9, 2026， [https://docs.ultralytics.com/usage/engine/](https://docs.ultralytics.com/usage/engine/)  
25. Fine-Tuning YOLOv12 for Custom Object Detection: Defected vs Normal Bottles \- Medium, 访问时间为 三月 9, 2026， [https://medium.com/@alouimohamed950/fine-tuning-yolov12-for-custom-object-detection-defected-vs-normal-bottles-7b1c46347b41](https://medium.com/@alouimohamed950/fine-tuning-yolov12-for-custom-object-detection-defected-vs-normal-bottles-7b1c46347b41)  
26. The Comprehensive Guide to Training and Running YOLOv8 Models on Custom Datasets, 访问时间为 三月 9, 2026， [https://towardsdatascience.com/the-comprehensive-guide-to-training-and-running-yolov8-models-on-custom-datasets-22946da259c3/](https://towardsdatascience.com/the-comprehensive-guide-to-training-and-running-yolov8-models-on-custom-datasets-22946da259c3/)  
27. Configuration \- Ultralytics YOLO Docs, 访问时间为 三月 9, 2026， [https://docs.ultralytics.com/usage/cfg/](https://docs.ultralytics.com/usage/cfg/)  
28. Explore YOLOv8: Latest in Object Detection Tech \- Viso Suite, 访问时间为 三月 9, 2026， [https://viso.ai/deep-learning/yolov8-guide/](https://viso.ai/deep-learning/yolov8-guide/)  
29. How to Train a YOLOv12 Object Detection Model on a Custom Dataset \- Roboflow Blog, 访问时间为 三月 9, 2026， [https://blog.roboflow.com/train-yolov12-model/](https://blog.roboflow.com/train-yolov12-model/)  
30. Best Folder Structure for a Machine Learning Project (with Extensibility & Maintainability in Mind) | by Govinnachiran | Medium, 访问时间为 三月 9, 2026， [https://medium.com/@govinnachiran/best-folder-structure-for-a-machine-learning-project-with-extensibility-maintainability-in-a0d31767a3cc](https://medium.com/@govinnachiran/best-folder-structure-for-a-machine-learning-project-with-extensibility-maintainability-in-a0d31767a3cc)  
31. Thoughts and tips on organizing models for a machine learning project \- Posit Community, 访问时间为 三月 9, 2026， [https://forum.posit.co/t/thoughts-and-tips-on-organizing-models-for-a-machine-learning-project/1716](https://forum.posit.co/t/thoughts-and-tips-on-organizing-models-for-a-machine-learning-project/1716)  
32. Deep Multiview Image Fusion for Soybean Yield Estimation in Breeding Applications \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC8240512/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8240512/)  
33. Recognition of soybean pods and yield prediction based on improved deep learning model, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC9880192/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9880192/)  
34. Pod-pose : an efficient top-down keypoint detection model for fine-grained pod phenotyping in mature soybean \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC12147338/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12147338/)  
35. Robust soybean seed yield estimation using high-throughput ground robot videos \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC11994694/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11994694/)  
36. Model Training with Ultralytics YOLO, 访问时间为 三月 9, 2026， [https://docs.ultralytics.com/modes/train/](https://docs.ultralytics.com/modes/train/)  
37. High-Precision Automated Soybean Phenotypic Feature Extraction Based on Deep Learning and Computer Vision \- PMC, 访问时间为 三月 9, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC11435354/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11435354/)  
38. Is it possible to modify YOLOv8 to use it as a feature extractor for other tasks? · Issue \#1724, 访问时间为 三月 9, 2026， [https://github.com/ultralytics/ultralytics/issues/1724](https://github.com/ultralytics/ultralytics/issues/1724)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABcAAAAYCAYAAAARfGZ1AAABHUlEQVR4Xu2Ur0+CURSGX5PJqtWN5GagWp3BQifSHMXCSPwDBKLJROSPsEIwSQDHKEw3mhMGDpw6eM/Ovdv9DhcFv0Lg2Z7tfu85O/fb/X4AO84LXdCGLaTlI1j36WtwnRq542u3vnDXa6nRMbRJnNE3+hVkp77ZUMYfwz1+kOUBmmdsAZqf2TCGNDZtSC6htY7J2/TcZFHy0AFXtkDuobV6kMn6xK1LQR6li/iRCPa4ivSWFugNnQe1KHaAkKXfdGBy3+uVh/8rvumRPtFPlx2GTf/Bn7c8uJBnl6eih/iQKjQ/toVtiJ23MIXmB7awDTKgZUOs33RjKtABOVvA6vCNN7qjE/oOfUtG9CfRoV+fDBxC/zdHyfKePTvNElGWUSRuS2OLAAAAAElFTkSuQmCC>