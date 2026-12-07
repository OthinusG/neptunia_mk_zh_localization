# 《超次元游戏 海王星 mk2》简体中文汉化

目标为 PS3 日版《超次元ゲイム ネプテューヌmk2》（`BLJM60992`）。随附导出标注已合并本体、升级补丁和 EBOOT，其中 EBOOT 条目标注为 01.01。范围包括界面、数据库、事件对白、选项、章标题和待判定的 EBOOT 字符串。导出排除了奖杯文本，另有 957 条 ASCII 记录仅见于导出统计。

## 当前基线

| 文本类型 | 记录数 |
| --- | ---: |
| 界面（GSTR） | 589 |
| 数据库（GBIN） | 7,840 |
| 对白 | 7,547 |
| 选项 | 10 |
| 章标题 | 10 |
| EBOOT | 31 |
| 合计 | 16,027 |

[工作语料](mk2_all_text_jp_zh.json)为 UTF-8 JSON，采用 CRLF。初始提交保存原始字节，16,027 个 `stable_id` 各自唯一，初始 `zh` 全为空。后续批次直接填写工作表的 `zh`，以 Git 中的基线复核日文和提取定位信息。

## 参与汉化

1. 从[工程计划](localization_project_plan.md)领取批次，按资产、脚本编号和 `stable_id` 查看上下文。
2. 依据[汉化规范](localization_standards.md)、[术语表](analysis/neptunia_glossary.json)和[术语证据索引](analysis/terminology_candidates.tsv)填写并复核译文。所有与初代共享的专有名词和固定游戏术语均以[初代汉化固定版本](https://github.com/OthinusG/neptunia_zh_localization/tree/c54ddae1cab888b58fc8791243ea9c7b44120cb3)为依据，包括嵌在对白、说明、复合道具或技能名中的专名。
3. 按计划完成结构及内容检查，更新[工程计划](localization_project_plan.md)和[修改索引](localization_modification_index.md)后提交。

当前交付是语料与工程文档基线。提取器、回填器、可运行补丁和游戏内验证属于后续里程碑。项目约定见 [AGENTS.md](AGENTS.md)，长期技术记录见 [MEMORY.md](MEMORY.md)。
