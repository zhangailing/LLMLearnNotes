## 图片与视频视觉理解技术文档

### 1. 概述
- **目标**: 系统化梳理图片与视频视觉理解的关键任务、主流模型、数据与评测方法，以及训练与部署实践。
- **应用场景**: 内容审核、检索推荐、自动驾驶/安防、工业质检、AR/VR、医疗影像、智能文档、短视频理解与创作。

### 2. 主要任务
- **图像分类**: 为整张图像打类别标签。
- **目标检测**: 在图像中定位并分类目标，输出边界框与类别。
- **图像分割**: 语义分割（像素级类别）与实例分割（像素级实例）。
- **关键点与姿态估计**: 人体/手部/面部关键点定位与骨架估计。
- **跟踪（MOT/MTMCT）**: 在视频中持续跟踪同一实例的轨迹。
- **动作识别**: 对视频片段进行动作类别识别（短时/长时）。
- **时空检测**: 视频中定位动作发生的时空位置（Tube）。
- **视频理解与检索**: 视频-文本检索、视频问答、视频字幕生成。
- **OCR/文档理解**: 文本检测/识别、版面分析、表单/票据/图表理解。
- **多模态理解**: 图文对齐、图像/视频到文本描述、VQA、Agent式视觉推理。
- **生成与编辑（相关）**: 图像/视频生成、编辑、补全与超分等（与理解互补）。

### 3. 模型与方法
#### 3.1 表征与基础骨干
- **CNN**: ResNet/ResNeXt/ConvNeXt，高效强鲁棒。
- **Transformer**: ViT/DeiT、Swin、ConvNeXt-V2，擅长全局建模。
- **自监督学习**: MoCo、SimCLR、BYOL、DINO、MAE，降低标注依赖。
- **多模态对齐**: CLIP、ALIGN、SigLIP，图文嵌入统一空间。

#### 3.2 检测与分割
- **两阶段检测**: Faster R-CNN 系列（高精度、较重）。
- **一阶段检测**: YOLOv5/8、YOLOX、RT-Det、FCOS（高效实时）。
- **DETR 家族**: DETR、DN-DETR、DINO-DETR（Transformer端到端）。
- **语义分割**: DeepLabv3+, SegFormer、HRNet+OCR。
- **实例/全景分割**: Mask R-CNN、YOLACT、CondInst、Mask2Former、Segment Anything（SAM）。

#### 3.3 跟踪与姿态
- **多目标跟踪**: SORT/DeepSORT、ByteTrack、OC-SORT、BoT-SORT。
- **ReID**: 多摄重识别（行人/车辆），辅助跨镜跟踪。
- **姿态估计**: OpenPose、HRNet、ViTPose、RTMPose、WholeBody。

#### 3.4 视频建模
- **3D CNN**: I3D、C3D、R(2+1)D，建模时空特征。
- **SlowFast**: 慢分支语义、快分支运动，兼顾精度与效率。
- **时空Transformer**: TimeSformer、Video Swin、ViViT、X-Clip。
- **视频分割/检测**: MaskTrack R-CNN、TubeR、VideoMAE（自监督预训）。

#### 3.5 多模态大模型（VLM/MLLM）
- **代表**: GPT-4o、Gemini、Claude、Qwen2-VL、LLaVA/LLaVA-Video、InternVL、MiniCPM-V。
- **能力**: 图像/视频描述、细粒度定位、VQA、视觉工具使用、复杂推理。
- **策略**: 指令微调（SFT）、偏好对齐（DPO/RLHF）、视觉-语言对齐（对比/互信息）。

#### 3.6 OCR 与文档智能
- **文本检测**: DB/EAST/PSENet、Differentiable Binarization。
- **文本识别**: CRNN、SAR、SVTR、TrOCR、PARSeq。
- **端到端**: Donut、LayoutLMv3、DocLayNet 生态、PaddleOCR 套件。

#### 3.7 3D 与新型表征（选）
- **NeRF/SDF**: 3D 重建与新视点合成。
- **GS（高斯泼溅）**: 高效可微渲染，视频/场景重建新路线。

### 4. 数据集与标注
- **分类**: ImageNet-1K/21K，CIFAR，Places。
- **检测/分割**: COCO、Objects365、OpenImages、Cityscapes、ADE20K。
- **姿态/跟踪**: COCO Keypoints、MPII、PoseTrack、MOT17/20、DanceTrack、BDD100K。
- **动作/视频**: Kinetics、Something-Something、UCF101、HMDB51、AVA、EPIC-Kitchens、YouCook2。
- **多模态与VQA**: MSRVTT、MSVD、YouCook、ActivityNet、TextCaps、TextVQA、VizWiz。
- **OCR/文档**: ICDAR、SynthText、PubLayNet、FUNSD、DocVQA。
- **合成与弱标注**: 合成数据、伪标注（Teacher-Student）、主动学习提升长尾与稀有类。

### 5. 评测指标
- **分类**: Top-1/Top-5 Accuracy、F1、AUC。
- **检测**: mAP@[.5:.95]、AP50/75、AR、Latency/FPS。
- **分割**: mIoU、PQ（全景分割）、Dice。
- **跟踪**: MOTA/MOTP、IDF1、IDs、HOTA、Track mAP。
- **动作/视频**: Top-1/5、mAP、mAP@IoU、tIoU（时序IoU）。
- **OCR**: 字词级准确率、SER/NER、Ed（编辑距离）。
- **生成/字幕**: BLEU、METEOR、CIDEr、SPICE；多模态采用人评或新的评测器。

### 6. 系统与训练实践
#### 6.1 数据与管线
- **清洗与去重**: 感知哈希、特征近邻、规则/模型过滤低质样本。
- **采样策略**: 类别均衡、难例挖掘、时序均匀/关键帧采样。
- **标注工具**: CVAT、Label Studio、VIA、Roboflow；QA 审核闭环。
- **数据版本**: DVC、LakeFS；明确可复现实验基线。

#### 6.2 训练配方
- **优化**: AdamW/SGD、Cosine LR、Warmup、EMA、梯度累积/裁剪、AMP 混合精度。
- **正则化**: RandAug/AutoAug、MixUp/CutMix、DropPath、Label Smoothing。
- **多任务/多模态**: 共享骨干+任务头、多损失权重平衡、Gradient Surgery。
- **自监督/蒸馏**: MAE/DINO/VideoMAE 预训练；蒸馏到轻量模型部署。
- **长视频**: 分片训练、Memory Bank、时序采样、缓存策略。

#### 6.3 工程与并行
- **框架**: PyTorch、JAX/Flax、MindSpore；视频可用 PyTorchVideo、MMAction2。
- **分布式**: DDP/FSDP、ZeRO、Pipeline/TP；显存优化（检查点、Flash-Attn）。
- **加速**: CUDA Graph、XLA、Triton Kernel、TensorRT 高级优化。

### 7. 部署与落地
- **导出**: TorchScript、ONNX、OpenVINO、Core ML。
- **加速**: TensorRT、CUDA/cuDNN、OpenVINO、QNN；INT8/FP16/FP8 量化与校准。
- **端侧**: TFLite、Core ML、NCNN、MNN；算子支持与算子替换。
- **流式视频**: 解码（NVDEC/VA-API）、批处理、小模型前筛、大模型复核；时延预算与缓存。
- **监控**: 质量回归监测、漂移检测、A/B 与灰度发布、隐私与合规。

### 8. 典型方案蓝图
- **实时安防检测跟踪**: RT-Det/YOLOv8n + ByteTrack，ReID 辅助跨镜；TensorRT FP16；流式多路复用。
- **短视频内容理解**: CLIP/SigLIP 提取帧特征 + 时序池化；Video-LLaVA 进行语义生成与 QA；构建检索召回→重排序。
- **工业质检**: 自监督（DINO/MAE）预训 + 小样本微调；异常检测（PaDiM/Cflow）与缺陷分割；端上 INT8 量化。
- **文档与票据**: DB+PARSeq/TrOCR OCR；版面分析（LayoutLMv3/Donut）；结构化解析与表格还原。

### 9. 风险与挑战
- **长尾与偏见**: 数据不均衡、群体偏见；需再采样/重加权/公平性评估。
- **鲁棒性与对抗**: 光照/遮挡/压缩失真/镜头抖动；对抗样本与安全攻击。
- **隐私与合规**: 人脸/车牌敏感信息；合规采集与匿名化。
- **可解释性**: Grad-CAM、可视化注意力、因果分析；对高风险场景提供证据链。

### 10. 参考与生态
- **通用库**: MMDetection、MMSegmentation、MMTracking、MMAction2、Detectron2、Ultralytics YOLO、OpenMMLab。
- **多模态**: LLaVA、Video-LLaVA、MiniCPM-V、InternVL、Qwen2-VL、OpenFlamingo。
- **论文与数据**: [Papers With Code](https://paperswithcode.com/)、[Papers Timeline](https://www.paperswithcode.com/trends)、[OpenDataLab](https://opendatalab.com/)。
- **部署**: [TensorRT](https://developer.nvidia.com/tensorrt)、[ONNX Runtime](https://onnxruntime.ai/)、[OpenVINO](https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/overview.html)。

### 11. 快速起步清单（Checklist）
- 明确业务目标与延迟/成本预算
- 选定任务与指标（mAP、mIoU、IDF1、Top-1 等）
- 组建数据策略（采集→清洗→标注→验证→版本化）
- 选择基线模型与训练配方（骨干、分辨率、增广、优化器）
- 建立评测与可视化面板（线上/线下一致性）
- 设计推理与加速方案（批量、量化、编译、并行）
- 上线监控与迭代（漂移/退化警报与回滚预案）

---
如需我基于你的具体业务数据与算力预算给出定制化方案（模型选择、指标预估与部署架构），告诉我数据规模、时延目标与平台（云/端/边）。
