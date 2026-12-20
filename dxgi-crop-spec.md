# DXGI 自定义裁剪规范（PC 云顶，agent 侧实现参考）

## 1. 采集
- DXGI Desktop Duplication 抓游戏窗口所在显示器，取物理像素，记录窗口客户区 rect（窗口模式以客户区为基准，禁止用显示器分辨率猜）。
- 只抓帧不注入、不读内存、不自动点击：识别+建议，BOSS 手动操作（合规线）。
- 帧率：常态 5fps 足够（商店/经济变化慢）；战斗期可降 2fps；海克斯/选秀界面出现时事件触发加密到 10fps 持续 3 秒。延迟预算：抓帧→裁剪→识别→建议总延迟 ≤1.5s（准备阶段约 30s，够用）；单区识别超时丢帧不排队。

## 2. 坐标映射
1. 客户区宽高比 >16:9：HUD 在居中 16:9 带内（超宽屏公开实测），band_w=h*16/9，x_offset=(w-band_w)/2；棋盘 3D 区可能铺满，单独标定。
2. 16:9（1920x1080/2560x1440/3840x2160）：相对坐标直套 regions.json。
3. 锚点校正（必做）：19.2 补丁移动过底部栏，固定坐标不可盲信。每局首帧模板匹配商店栏边框+金币图标定锚，算偏移量修正全部底部区域；锚点匹配失败则提示重新标定，不输出猜测状态。

## 3. 区域定义格式
见 regions.json：{id, rect:[x0,y0,x1,y1]相对坐标, confidence, method}。confidence 分 measured/approx/extrapolated/unverified，unverified 区域识别结果必须带低置信标记。

## 4. 裁剪与预处理
- 商店卡：整卡裁剪后分两路——上半卡面 splash 分类（champions 卡面素材训练），下半名字条 OCR 校验；费用看边框颜色+右下数字。
- 数字区（金币/血量/等级/经验/倒计时）：放大 2x、二值化后 OCR；金币/血量做时序平滑（突变>阈值且下一帧不一致则丢弃）。
- 备战席 9 格、商店 5 格：等分切格逐格分类，空格用空槽模板先判。
- 棋盘：整区送 YOLO/分类，输出格位（4行x7列）+弈子+星级+装备小图标。
- 羁绊面板：逐行图标模板+档位数字；对手列表：8 行等分，血量 OCR。

## 5. 接口
输入：{frame_id, ts, client_rect, crops:{region_id: image}}
输出状态 JSON：
```json
{"ts":0,"stage":"3-1","timer":18,"level":6,"xp":[0,36],"gold":34,"hp":91,
 "shop":[{"slot":1,"champion":"Lux","cost":2,"conf":0.97}],
 "bench":[null,{"champion":"Kennen","star":1,"items":[]}],
 "board":[{"row":0,"col":3,"champion":"Jax","star":2,"items":["..."]}],
 "traits":[{"name":"...","count":3,"tier":1}],
 "opponents":[{"hp":96,"alive":true}],
 "augment_choice":null,"phase":"prep|combat|carousel|augment|result",
 "confidence_flags":["shop_card_5:extrapolated"]}
```
phase 先判（商店栏可见=prep/combat，海克斯三卡=augment，圆环=carousel），再跑对应区域，省算力。

## 6. 待实机标定清单
bench y 范围、item_bench、shop_card_5、augment_choice 三卡坐标、board 28 格格心、超宽屏 board 铺满范围。方法：1920x1080 开局各界面截图一张，画框核对 regions.json 后改 confidence 为 measured。
