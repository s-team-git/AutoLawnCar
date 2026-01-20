# 面向草坪环境的小车自动驾驶技术研究

> 基于扩散策略与BEV投影的自主探索与建图

[![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-blue)](https://ystkc.github.io/Carla-Demo/)

## 📋 项目简介

本项目旨在开发一种基于**纯视觉、扩散策略和BEV投影**的自主探索与建图框架，用于草坪环境下的自动驾驶小车。项目利用 YOLOv8 和 NoMaD 等先进算法，在保证低成本（仅使用RGB-D相机）的同时，实现高鲁棒性、高实时性的自主导航。

## ✨ 主要特性

- **创新的双路径特征提取机制**：结合NoMaD扩散策略生成多样性轨迹，通过BEV验证确保安全
- **自适应空间注意力模型**：YOLOv8-seg实现草坪/非草坪像素级分割，在复杂光照下保持高鲁棒性
- **边缘端实时推理优化**：通过TensorRT加速，将推理时间从4000ms降至200-300ms
- **三维可视化结果展示**：BEV鸟瞰视角提供全局地图与路径规划可视化

## � 部署说明

这是一个纯静态 HTML 网站，无需任何构建工具。

1. 将项目推送到 GitHub 仓库
2. 进入 Settings → Pages
3. Source 选择 `Deploy from a branch`
4. Branch 选择 `main` / `root`
5. 保存后访问 `https://s-team-git.github.io/AutoLawnCar/`

## 📁 项目结构

```
Carla-Demo/
├── index.html          # 主页面
├── README.md           # 项目说明
└── static/
    ├── img/            # 图片资源
    ├── video/          # 视频资源
    └── pdf/            # PDF 资源
```

## 📚 参考文献

1. Sridhar A, et al. NoMaD: Goal Masked Diffusion Policies for Navigation and Exploration. ICRA 2024
2. Sani E, et al. Improving the ROS 2 Navigation Stack. ICRA 2024
3. Jocher G, et al. Ultralytics YOLOv8. 2023
4. NVIDIA TensorRT. 2024

## 👥 研究团队

中山大学 | 大创项目

---

© 2025 中山大学
