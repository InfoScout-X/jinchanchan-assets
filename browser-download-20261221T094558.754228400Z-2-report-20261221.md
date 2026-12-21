# 2026-12-21 YOLO/OCR 改进报告

## YOLO
- 数据: GitHub synth 3000 + 真实帧 train17 商店卡面复制粘贴/备战席棋盘粘贴, calibration4 留出, test_locked 全帧不在仓库未用
- 商店真实帧: train 召回 62/62=100% 身份 100%; calibration 召回 9/18=50% 身份 4/18=22.2% (基线 train 8.1% calibration 0%)
- 棋盘/备战席合成留出(calibration背景): 备战席 313/313 召回100% 身份100%; 棋盘 282/282 召回100% 身份248/282=87.9%
- 验证集 mAP50 0.857 P0.846 R0.765

## OCR
- 六字段含血量hp, v3初始化纯合成低学习率15轮, test_locked只盲测未进训练
- test_locked盲测: countdown10/12 gold9/9 level9/9 stage9/11 xp8/9 合计45/50=90% (与v3持平)
- hp合成留出 1500/1500; 真实hp无标注未盲测
