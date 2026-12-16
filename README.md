# PowerLine-MTYOLO: Multitask YOLO for Power Cable Segmentation and Broken Strand Detection

**A lightweight, one-stage deep learning framework for simultaneous power cable segmentation and broken strand detection in UAV-based power line inspection.**

<p align="center">
  <a href="https://doi.org/10.3390/drones9070505">
    <img src="https://img.shields.io/badge/Paper-Drones%202025-blue" alt="Paper">
  </a>
  <img src="https://img.shields.io/badge/Framework-YOLOv8-orange" alt="YOLOv8">
  <img src="https://img.shields.io/badge/Tasks-Detection%20%7C%20Segmentation-green" alt="Tasks">
  <img src="https://img.shields.io/badge/Platform-UAV%20Inspection-lightgrey" alt="UAV Inspection">
  <img src="https://img.shields.io/badge/License-AGPL--3.0-red" alt="License">
</p>

---

## 1. Overview

Power transmission lines require regular inspection to identify structural defects and prevent potential failures. Unmanned Aerial Vehicles (UAVs), combined with deep learning and computer vision, offer an efficient solution for automated power line inspection.

However, conventional approaches often use separate models for cable segmentation and anomaly detection, increasing computational overhead and limiting their suitability for real-time applications.

**PowerLine-MTYOLO** addresses this challenge through a lightweight, one-stage multitask YOLO framework that simultaneously performs:

- **Power cable segmentation:** Pixel-level segmentation of power transmission cables.
- **Broken strand detection:** Detection of broken or damaged cable strands.

Built upon the A-YOLOM architecture and YOLOv8, PowerLine-MTYOLO introduces four specialized components:

- SDPM
- HAD
- EFR
- Shape-Aware WiseIoU Loss

These components aim to improve geometric feature representation, structural consistency, and bounding box localization.

The proposed framework is designed for UAV-based power line inspection, automated electrical infrastructure monitoring, and fine-structure defect detection.

## 2. Key Contributions

- A unified multitask architecture for simultaneous power cable segmentation and broken strand detection.
- Four specialized modules designed to improve feature representation and detection performance.
- The **Merged Public Power Cable Dataset (MPCD)**, an aggregated and relabeled dataset for multitask learning.
- Experimental improvements over A-YOLOM, reaching up to **+10.68% mAP50** and **+1.7% IoU**.
- A lightweight model that achieves these improvements with a smaller model footprint while maintaining the same inference speed as A-YOLOM.

## 3. Video Demonstration

<p align="center">
  <a href="https://drive.google.com/file/d/1IDv4q4U8GqUEUcDtWPi5VUOeRUHWT77L/view?usp=drive_link">
    <img src="https://github.com/user-attachments/assets/edbccd9c-1082-46ca-bbdb-7344cebc93aa" alt="PowerLine-MTYOLO UAV power line inspection demonstration" width="85%">
  </a>
</p>

The UAV footage shown in this demonstration was **not included in the MPCD training dataset**. It was used exclusively for visual evaluation to illustrate the model's generalization to unseen real-world inspection scenarios.

## 4. Dataset: Merged Public Power Cable Dataset (MPCD)

We introduce the **Merged Public Power Cable Dataset (MPCD)**, an aggregated and relabeled dataset designed for multitask power cable segmentation and broken strand detection.

The dataset combines five publicly available Roboflow datasets.

### Dataset statistics

| Dataset characteristic | Quantity |
|---|---:|
| Images | 1,871 |
| Power cable segmentation masks | 2,501 |
| Broken cable annotations | 1,906 |

<img width="2523" height="2684" alt="image" src="https://github.com/user-attachments/assets/dbebc64b-99e2-4e62-a1ed-cd8b9c45a29a" />


### Download

**[Download the MPCD dataset (Google Drive)](https://drive.google.com/file/d/1ipKGaDK4-8_SjzC-XMNmWoAaYQEhqfY5/view?usp=sharing)**

MPCD can be used for research on:

- Power cable and transmission line segmentation.
- Broken strand and cable defect detection.
- UAV-based electrical infrastructure inspection.
- Multitask object detection and instance segmentation.
- Deep learning for power line monitoring.

Please refer to the original dataset sources and their respective licensing terms when using MPCD.

## 5. Pretrained Weights and Reproducibility

You can reproduce the inference and training pipeline using the provided Google Colab notebook.

### Google Colab

**[Open the PowerLine-MTYOLO Google Colab Notebook](https://colab.research.google.com/drive/1A0yTIyYsBfRdpleP5uwZb8QD4S04Rrjg?usp=sharing)**

### Pretrained model

A pretrained PowerLine-MTYOLO-NANO model is available:

**[Download PowerLine-MTYOLO-NANO (150 Epochs)](https://github.com/phd-benel/PowerLine-MTYOLO/blob/main/PowerLine-MTYOLO-NANO-150Epochs.pt)**

The Colab notebook provides an accessible starting point for running inference and reproducing the training pipeline.

## 6. Code Availability

The project code is available through the following Google Drive link:

**[Access the PowerLine-MTYOLO source code](https://drive.google.com/file/d/1oZNsT5ww-G0Fb78DEtVikizqLAy1_vEs/view?usp=sharing)**

For questions, issues, or contributions, please use the GitHub repository.

## 7. Publication and Citation

If you use PowerLine-MTYOLO or MPCD in your research, please cite the following publication:

Benelmostafa, B.-E.; Medromi, H. PowerLine-MTYOLO: A Multitask YOLO Model for Simultaneous Cable Segmentation and Broken Strand Detection. *Drones* **2025**, *9*, 505.

**DOI:** https://doi.org/10.3390/drones9070505

### BibTeX

```bibtex
@article{benelmostafa2025powerline,
  author  = {Benelmostafa, Badr-Eddine and Medromi, Hicham},
  title   = {{PowerLine-MTYOLO}: A Multitask {YOLO} Model for Simultaneous Cable Segmentation and Broken Strand Detection},
  journal = {Drones},
  year    = {2025},
  volume  = {9},
  pages   = {505},
  doi     = {10.3390/drones9070505}
}
```

## 8. Acknowledgments

We acknowledge:

- The **Ultralytics YOLO team** for providing the YOLO framework.
- The **Roboflow community** for the publicly available datasets used to construct MPCD.
- Wang et al. for their A-YOLOM architecture, which served as the architectural basis and inspiration for this work: [YOLOv8-multi-task](https://github.com/JiayuanWang-JW/YOLOv8-multi-task).

## 9. License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

See the [LICENSE](LICENSE) file for details.

---

##  项目简介

### PowerLine-MTYOLO：基于深度学习的无人机输电线路巡检与电力电缆缺陷检测

**PowerLine-MTYOLO** 是一种面向智能电力巡检和输电线路自动化检测的轻量级多任务深度学习模型，基于 YOLOv8 和 A-YOLOM 架构开发，专为无人机（UAV）航拍图像中的电力电缆分割与断股缺陷检测而设计。

该项目将目标检测（Object Detection）与图像分割（Image Segmentation）整合到统一的 YOLO 多任务学习框架中，可同时实现：

- **输电线路电缆分割（Power Cable Segmentation）**
- **电力电缆断股检测（Broken Strand Detection）**
- **无人机电力巡检（UAV-based Power Line Inspection）**
- **输电线路结构缺陷识别与智能监测（Power Line Defect Detection）**

与传统的独立检测模型相比，PowerLine-MTYOLO 通过统一的多任务网络架构，旨在提高检测效率、定位精度和模型部署能力，为智能电网、电力设备状态监测及输电线路自动化巡检提供一种深度学习解决方案。

### MPCD：公开电力电缆数据集

本项目还提供 **MPCD（Merged Public Power Cable Dataset）**，这是一个面向电力线路计算机视觉研究的公开数据集，由多个公开数据源整合和重新标注而成，包含：

- 1,871 张图像（Images）
- 2,501 个电缆分割标注（Cable Segmentation Masks）
- 1,906 个断股检测标注（Broken Strand Annotations）

该数据集可用于 YOLO 模型训练、目标检测、语义分割、多任务学习、无人机航拍图像分析及电力基础设施缺陷识别等研究。

### 研究方向与应用

PowerLine-MTYOLO 适用于以下研究领域：

- 人工智能与深度学习（Artificial Intelligence & Deep Learning）
- 计算机视觉与图像处理（Computer Vision & Image Processing）
- YOLO 目标检测与图像分割（YOLO Object Detection & Segmentation）
- 无人机航拍图像智能分析（UAV Image Analysis）
- 输电线路巡检与电力设备缺陷检测（Power Line Inspection & Defect Detection）
- 智能电网与电力基础设施监测（Smart Grid & Infrastructure Monitoring）
- 多任务学习与轻量化神经网络（Multitask Learning & Lightweight Neural Networks）

### 项目资源与论文

- **GitHub 项目：** https://github.com/phd-benel/PowerLine-MTYOLO
- **学术论文（MDPI Drones, 2025）：** https://doi.org/10.3390/drones9070505
- **MPCD 数据集：** [Google Drive](https://drive.google.com/file/d/1ipKGaDK4-8_SjzC-XMNmWoAaYQEhqfY5/view?usp=sharing)
- **Google Colab：** [在线训练与推理](https://colab.research.google.com/drive/1A0yTIyYsBfRdpleP5uwZb8QD4S04Rrjg?usp=sharing)

欢迎从事人工智能、计算机视觉、无人机技术、电力系统及智能电网研究的科研人员使用本项目和 MPCD 数据集开展学术研究。

如在论文中使用本项目，请引用上述学术论文。
---

## Contact

For questions, bug reports, or research collaboration, please open an issue in this repository.

**Repository:** https://github.com/phd-benel/PowerLine-MTYOLO
