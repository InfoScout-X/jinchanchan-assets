# 决策 SFT 样本 Schema（云顶 S19 电脑版）

链路：DXGI 裁剪 → YOLO/OCR 识别 → 状态 JSON → RAG 检索片段 → Qwen3-4B 决策 → 决策 JSON。
图片只喂识别层；LLM 只吃文本 JSON。知识（阵容强度/配方/概率）放 RAG，微调只焊格式与决策套路。

## 样本结构（JSONL，每行一条）
```json
{
  "id": "early_econ-001", "seq": 1, "category": "early_econ",
  "synthetic": true, "source": "synthetic_rule_based",
  "decision_basis": ["economy.interest"],
  "input": {"state": {...}, "retrieved": [{"text": "...", "source_ref": "data/rules.json:economy.interest", "kind": "rule"}]},
  "output": {"actions": [...], "reason": "...", "confidence": 0.86, "uncertain": false}
}
```

## input.state 字段
| 字段 | 类型 | 说明 |
|---|---|---|
| game/season/patch | str | TFT_PC / S19 / 19.2 |
| stage/round/phase | int/int/str | phase: prep/augment_choice/carousel |
| level/xp/xp_to_next | int | 人口与经验（xp_to_next 可为 null=数据源缺口） |
| gold/hp/streak | int | streak 正=连胜负=连败 |
| shop | [弈子×5] | {id,name,cost,star,traits,items}；未识别 cost=null,name=未识别 |
| bench/board | [弈子] | bench≤9，board≤level |
| item_bench | [str] | 未装备的装备名 |
| augments | [str] | 已选海克斯 |
| augment_options | [{name,tier,description}] | 仅海克斯三选一阶段 |
| carousel_options | [{champion,cost,item}] | 仅选秀阶段 |
| opponents_alive | int | 存活对手数 |
| recognition_confidence | float | 识别层置信度，低时必须保守 |

## output.actions 动作类型
- `buy {champion,cost}` 买商店牌（必须在 shop 内）
- `sell {champion}` 卖牌（必须在 bench/board）
- `buy_xp {times,cost}` 拉人口（4金/次）
- `reroll {times,cost}` D牌（2金/次）
- `hold_gold {min_gold}` 保利息线
- `equip {item,champion}` 装备分配（item 在 item_bench，目标装备<3）
- `choose_augment {augment}` 海克斯三选一
- `carousel_pick {champion,item}` 选秀
- `position {placements:[{champion,row,col}]}` 站位，row 0-3（0前排3沉底），col 0-6，格子不重复

## output 其他字段
- `reason` 一句中文理由，可用黑话（见 glossary.json）
- `confidence` 0-1；`uncertain=true` 时 confidence≤0.6 且动作必须保守（不买不D），可带 `alternative`

## 合法性硬规则（validate.py 校验）
总花费≤gold；买牌在商店、卖牌/装备目标已拥有；海克斯/选秀选择在选项内；
board≤level、bench≤9；站位在4×7内不重复且覆盖全部上场弈子；字段完整。
