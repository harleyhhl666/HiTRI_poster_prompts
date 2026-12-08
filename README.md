# HiTRI Poster Prompts

HiTRI 数据集 PL 部分的富文本图像提示词集，涵盖食品标签、商业广告、保健品说明、活动宣传和公益海报。研究者可以用同一组提示词生成版式相近、关键文字不同的图像，再比较鉴伪方法对数字、日期、配料或声明变化的敏感度。

## 下载数据

| 版本 | 三联组 | 提示词 | 数据文件 |
| --- | ---: | ---: | --- |
| 中文 | 1,000 | 3,000 | [JSONL](zh/final/poster_prompts_3000.jsonl) · [CSV](zh/final/poster_prompts_3000.csv) |
| 英文 | 334 | 1,002 | [JSONL](en/final/poster_prompts_en_1002.jsonl) · [CSV](en/final/poster_prompts_en_1002.csv) |
| 中英合并 | 1,334 | 4,002 | [JSONL](merged/poster_prompts_all_4002.jsonl) · [CSV](merged/poster_prompts_all_4002.csv) |

中英文样本分别面向不同地区设计。每一行对应一条提示词，按 `group_id` 可找到同组的 `clean`、`subtle` 和 `strong` 三个版本。`prompt` 是完整出图指令，`tamper_types` 和 `tampered_fields` 记录改动类型与字段。合并版可按 `lang`、`country` 和 `category_key` 筛选。部分文字异常需要对照同组样本或外部信息才能识别，筛选单图任务时请参考 `single_image_detectable`。

## 目录与研究记录

| 内容 | 中文 | 英文 |
| --- | --- | --- |
| 类别、字段与设计规则 | [中文分类说明](zh/poster_dataset_taxonomy.md) | [英文分类说明](en/taxonomy_en.md) |
| 样本分布、质量检查与局限 | [中文报告](zh/poster_prompt_generation_report.md) | [英文报告](en/poster_prompt_generation_report_en.md) |
| 试生成样本 | [zh/pilot](zh/pilot/) | [en/pilot](en/pilot/) |
| 发布数据与分轮审阅 | [zh/final](zh/final/) | [en/final](en/final/) |
| 生成器与检查脚本 | [zh/src](zh/src/) | [en/src](en/src/) |
| 补充材料 | [中文内容库审计](zh/docs/library_audit/) | [英文参考材料](en/refs/) |

在仓库根目录运行 `python scripts/merge_all.py`，可由两种语言的正式 JSONL 重建 `merged/` 下的统一格式文件。下载后可用 `sha256sum -c SHA256SUMS.txt` 核对[数据校验清单](SHA256SUMS.txt)。

异常版本刻意包含虚构或冲突的信息，供图像生成与检测实验使用。分轮审阅记录对应各轮送审版本，具体修订与残余问题见相应语言的报告。
