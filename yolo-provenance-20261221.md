# YOLO 权重 Provenance 记录（2026-12-21）

## 权重文件

- 文件名：`yolo-best-20261221.pt`
- 仓库：`InfoScout-X/jinchanchan-assets`（Public，main 分支）
- 文件页：https://github.com/InfoScout-X/jinchanchan-assets/blob/main/yolo-best-20261221.pt
- 大小：23078826 字节
- SHA-256：`8bdb7ec33aa9b3323fdcff409fa41e9273f21b94c9850465ceb106605ac25463`
- 实例源路径：`/workspace/runs/detect/train/weights/best.pt`

## 训练信息

- 目标游戏：《金铲铲之战》（非云顶之弈；云顶数据已于 2026-12-20 彻底剔除隔离）
- 训练时间：2026-12-21 06:19–08:16 CST（约 1.914 小时）
- 训练环境：AMD Radeon 云，AMD Radeon PRO W7900D 48GB，1 GPU / 16 核 / 55GB
- 轮次：50 epochs，正常完成（YOLO_EXIT 0）
- 数据集：synth-jinchanchan（`synth-jinchanchan.zip`，16,785,221 字节）
  - train 7200 张 / val 800 张
  - 677 类（英雄 94 + 装备 170 + 海克斯 364 + 羁绊 49，均为腾讯官方图标）
  - 坐标系：金铲铲 regions-jinchanchan + 修正后金币框；背景为金铲铲 clean 真帧裁剪
  - test_locked 帧未进入训练集
- 指标（合成验证集）：epoch48 mAP50 0.864 / mAP50-95 0.864，P 0.737，R 0.888
  - 注意：合成指标不代表真实帧表现，真实盲测（test_locked 13 帧）待跑

## Checkpoint 元数据说明（epoch=-1 / best_fitness=null）

checkpoint 内记录的 `epoch=-1`、`best_fitness=null`，即训练轮次与最佳指标字段未写入。
这是**记录（provenance）缺陷，不是训练缺陷**：

- 权重本身可正常加载推理；
- 训练过程有日志证据（50 epochs 完成、epoch35 mAP50 0.847、epoch48 mAP50 0.864）；
- 但仅凭 checkpoint 文件无法自证它来自哪一次完整训练、哪个数据集版本、哪次最佳保存。

本文件即为补齐的来源追踪记录：权重 SHA-256 与大小如上，与实例源文件一致，
可据此核对仓库文件即为 2026-12-21 06:19–08:16 CST 这次 50 epochs 训练的产物。
