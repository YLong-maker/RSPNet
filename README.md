# RSPNet: Towards Universal Lightweight Road Surface Perception Network
## Abstract:

Accurate and real-time deep learning-based road surface condition perception is crucial for autonomous driving. Existing methods predominantly utilize general vision networks, resulting in substantial computational redundancy. Moreover, the inherent low-pass filtering nature of standard convolutions often causes over-smoothing and the loss of fine-grained textures during deep feature extraction. To address these issues, we propose RSPNet, a universal lightweight network tailored for road surface features. Specifically, RSPNet introduces wavelet convolution(WTConv) for frequency decoupling to explicitly preserve high-frequency edge details. It also employs star operation(SO) to achieve high-dimensional non-linear feature mapping under low computational constraints, effectively handling complex visual patterns. Simultaneously, multi-scale depthwise convolution(MSDeConv) are utilized to expand the receptive field, while identity mapping is adopted to reduce semantic redundancy and accelerate inference speed. Based on these designs, an extremely lightweight vision model is constructed. Furthermore, to mitigate the long-tailed distribution problem, we construct the RSCD-Expand dataset by supplementing 32,427 field-collected samples, achieving a more balanced class distribution. Extensive experiments on three public datasets across road classification, reconstruction, and segmentation tasks demonstrate that RSPNet achieves the optimal performance trade-off. Evaluations on the expanded dataset show significant improvements in F1-Score and Recall, effectively alleviating the model’s statistical bias toward majority classes. Finally, edge-device inference tests verify the real-time inference capability of RSPNet, while real-vehicle validation demonstrates its adaptability and engineering feasibility in complex real-world driving environments.We provide the project repository at: https://github.com/YLong-maker/RSPNet.

### Network framework
<div align="center">
    <img width="1525" height="1179" alt="image" src="https://github.com/user-attachments/assets/a129045a-7ff1-4498-a606-46d3d6f2dd01" />
    </div>

### Full Work Summary
<img width="2137" height="702" alt="image" src="https://github.com/user-attachments/assets/49431823-a324-49f5-8607-04a7dd9c82a4" />
" />

| Dataset Creation and Processing | Performance of road surface classification on RSCD |
| :---: | :---: |
| <img alt="image" src="https://github.com/user-attachments/assets/caa55eac-42ca-417d-a15b-63d72a3d4970" height="450" /> /> | <img alt="fig5" src="https://github.com/user-attachments/assets/f27f6c49-b9f5-488d-9e41-520600bd903e" height="450" />|

### deployment，Please visit the demo video at https://youtu.be/TYj458w9ep4
<img width="2437" height="678" alt="image" src="https://github.com/user-attachments/assets/2b293012-3074-4192-ada2-970ebd73e4c8" />

## Main results

#### 1.Road Surface Classification on [RSCD](https://thu-rsxd.com/rscd/) Dataset

| Model | #Params | FLOPs | Top-1 (%) ↑ | Top-5 (%) ↑ | Recall (%) ↑ | F1 (%) ↑ | Throughput (img/s) ↑ | Weights & Logs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| RSPNet-S | 1.41M | 246.4M | 91.08±0.05 | 99.82±0.02 | 87.81±0.10 | 88.29±0.14 | 10791 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/model_val_acc_89.71_epoch_97.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSCNet_S.csv)|
| RSPNet-M | 2.17M | 359.3M | 91.60±0.03 | 99.85±0.01 | 88.60±0.08 | 89.09±0.09 | 8048 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/model_val_acc_89.86_epoch_96.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSCNet_M.csv) |
| RSPNet-L | 3.69M | 554.9M | 92.01±0.03 | 99.84±002 | 89.05±0.02 | 89.49±0.02 | 5844 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSPNet_L.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSCNet_L.csv) |

#### 2.Road Surface Classification on RSCD-Expand Dataset
Expand Data visit at https://doi.org/10.5281/zenodo.19177795

| Model | Top-1 (%) ↑ | Top-5 (%) ↑ | F1 (%) ↑ | Recall (%) ↑ | Weights & Logs |
| :--- | :---: | :---: | :---: | :---: | :---: |
| RSPNet-S | 91.03 | 99.85 | 88.84 | 88.46 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/model_val_acc_88.92_epoch_90_ex.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSPNet_S_ex.csv) |
| RSPNet-M | 91.72 | 99.85 | 89.95 | 89.60 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/model_val_acc_89.49_epoch_94_ex.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSPNet_M_ex.csv) |
| RSPNet-L | 91.87 | 99.82 | 90.01 | 89.62 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/model_val_acc_89.96_epoch_93_ex.pth) \| [log](https://github.com/YLong-maker/RSPNet/releases/download/weight/RSPNet_L_ex.csv) |

#### 3. Road Surface Reconstruction on [RSRD](https://thu-rsxd.com/rsrd/) Dataset

**Framework: [RoadBEV](https://ieeexplore.ieee.org/document/10618926)-mono** 

| Backbone | Params (M) | Abs.err (cm) ↓ | RMSE (cm) ↓ | >0.5cm (%) ↓ | weight |
| :--- | :---: | :---: | :---: | :---: | :---: |
| RSPNet-M | 26.9 | 1.907±0.03 | 2.139±0.03 | 77.25±0.27 | [weight](https://github.com/YLong-maker/RSPNet/releases/download/weight/checkpoint_epoch33_004920.ckpt) |

#### 4.Road Surface Segmentation on [IDD](https://www.kaggle.com/code/mitanshuchakrawarty/semantic-segmentation-of-indian-roads) Dataset
Evaluated on two different segmentation frameworks.

**Framework: [Semantic FPN](https://arxiv.org/abs/1901.02446)**
| Backbone | Params (M) | GFLOPs | mIOU (%) ↑ | Weights |
| :--- | :---: | :---: | :---: | :---: |
| RSPNet-L | 6.52 | 84.17 | 89.13±0.04 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/epoch_46_miou_0.9065_.pth) |

**Framework: [U-Net](https://arxiv.org/abs/1505.04597)** 
| Backbone | Params (M) | GFLOPs | mIOU (%) ↑ | Weights |
| :--- | :---: | :---: | :---: | :---: |
| RSPNet-L | 4.55 | 28.94 | 89.20±0.07 | [model](https://github.com/YLong-maker/RSPNet/releases/download/weight/epoch_50_miou_0.9090.pth) |

## Environment Setup

We recommend using [Anaconda](https://www.anaconda.com/) to manage your environment. The code has been tested with **Python 3.8.20**.

#### 1. Create a Conda Environment

```bash
conda create -n rspnet python=3.8.20
conda activate rspnet
```
#### 2. Install Dependencies
You can install them via pip. Note that PyTorch with CUDA 11.8 requires a specific index URL:
```bash
# Install PyTorch with CUDA 11.8
pip install torch==2.3.0+cu118 --extra-index-url [https://download.pytorch.org/whl/cu118](https://download.pytorch.org/whl/cu118)
```
#### 3.Install other requirements
```bash
pip install open3d==0.11.2 Pillow==10.4.0 pywaveletsf==1.4.1 numpy tqdm scikit-learn albumentations
```

## Dataset Prepared

#### 1. Prepare  RSCD/RSCD-Expand Dataset

```text
DATA_SET/
├── train/
│   ├── class1/
│   │   ├── image1.jpg
│   │   ├── image2.jpg
│   │   └── ...
│   ├── class2/
│   │   └── ...
│   └── ...
├── val/
│   ├── class1/
│   │   ├── image1.jpg
│   │   ├── image2.jpg
│   │   └── ...
│   ├── class2/
│   │   └── ...
│   └── ...
└── test/
    ├── class1/
    │   ├── image1.jpg
    │   ├── image2.jpg
    │   └── ...
    ├── class2/
    │   └── ...
    └── ...
```
#### 2. Prepare RSRD Dataset
```text
Please follow the dataset setup method of the RoadBEV open-source code
``` 
#### 3. Prepare IDD Dataset

Please organize the IDD dataset in the standard VOC format as shown below:

```text
dataset/
└── VOC2012/
    ├── ImageSets/
    │   └── segmentation/
    │       ├── test.txt
    │       ├── train.txt
    │       └── val.txt
    ├── JPEGImages/
    │   ├── Image_0.jpg
    │   ├── Image_1.jpg
    │   ├── Image_2.jpg
    │   ├── Image_3.jpg
    │   └── Image_4.jpg
    └── SegmentationClass/
        ├── Image_0.png
        ├── Image_1.png
        ├── Image_2.png
        ├── Image_3.png
        └── Image_4.png
``` 
## Citation
```text
@article{long2026rspnet,
  title={RSPNet: Towards Universal Lightweight Road Surface Perception Network},
  author={Long, Yong and Deng, Zhaoxue and Hao, Bingsen and Liu, Guofang and Sun, Kangyao and Zhao, Shuen},
  journal={Expert Systems with Applications},
  pages={132831},
  year={2026},
  publisher={Elsevier}
}
``` 
