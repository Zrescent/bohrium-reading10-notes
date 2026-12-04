---
name: reading10-structured-notes
description: 从单篇中英文科研 PDF 生成与原文章节对齐的结构化笔记，逐条保留页码、章节、短引文、数值单位与方法条件，并脚本核验证据；适用于论文卡片、章节笔记、证据对照和缺失/冲突标注。不用于纯翻译、论文审稿、无原文的研究空白编造或多篇文献综述。
---

# 阅读10｜可追溯的结构化论文笔记

## 目标与边界

将真实论文转换为六字段卡片：研究问题、数据、方法条件、关键发现、局限、可复用点，同时保留原文章节顺序和逐页文本定位。原文陈述与“可复用点”推断必须分开。不得把示例或领域标签当作论文内容。

`SKILL_ROOT` 指本 `SKILL.md` 所在目录；所有脚本均以此解析，不依赖当前工作目录。仅需 Python 3.10+ 标准库和 Poppler `pdftotext`。若 `pdftotext` 不在 PATH，用 `PDFTOTEXT` 指定。字段和草稿结构见 [reference/schema.md](reference/schema.md)，失败矩阵见 [reference/workflow.md](reference/workflow.md)。

## 正式案例流程

1. 读取 `/input/case.json` 与同目录实际材料，记录 `case_id`、`output_contract`、文件路径和用户问题。先确认 PDF 存在且可读；不要假定固定字段名或预先填写正式答案。
2. 尽早创建 `/app/work` 与 `/app/output`。材料或工具缺失时，仍写 `/app/output/result.json`，保留全部合同字段、`case_id`、`status=failed` 或 `partial`、原因及人工接管位置。
3. 从 Skill 根目录调用：

   ```bash
   python "$SKILL_ROOT/scripts/reading10.py" extract \
     --pdf /input/ACTUAL.pdf \
     --out /app/work/pages.jsonl \
     --raw-out /app/work/bbox.xhtml \
     --report /app/work/extraction.json \
     --layout column_aware
   ```

   `pages.jsonl` 每行是一页，含 1-based 页码、页面尺寸、逐词/逐行 bbox、阅读顺序、章节、原文与空白归一文本。`baseline` 仅用于对照，不用于正式结果。
4. 逐页阅读文本；双栏按输出顺序使用，但仍需结合 bbox 和章节标题检查跨栏标题、表格与页眉页脚。无文本层页面不得猜测。表格结构抽不准时，保留表题、页码、可确认单元格及限制，不拼凑行列。
5. 将经 Agent 阅读的草稿写为 `/app/work/draft.json`，结构遵循字段字典。每条实质性结论至少有一个 `evidence` 锚点；`quote` 是该页原文的短而完整的连续片段，须包含支撑结论所需的数字、单位和条件。缺失字段使用空数组，由核验器写入 `not_reported`。可复用点使用 `claim_type=inference`，不得冒充作者结论。
6. 摘要与结果分开记录 `source_context`。同一指标出现不同数值、样本或条件时分别建 claim 并保留各自出处，不投票、不平均、不用摘要覆盖结果。指标保留 `metric/value/unit/sample/conditions/source_context`；原文未给的信息写 `not_reported`。
7. 执行硬核验并生成全部交付物：

   ```bash
   python "$SKILL_ROOT/scripts/reading10.py" verify \
     --case /input/case.json \
     --pages /app/work/pages.jsonl \
     --draft /app/work/draft.json \
     --out-dir /app/output
   ```

8. 阅读 `unverified.json`、`contract_report.json` 与 `result.json`。若锚点未命中，回到相同页码修改草稿中的短引文或标为不确定，再重新执行 `verify`；不要直接修改 `result.json` 伪装通过。优先人工抽查结论数字、单位、样本、方法条件、页码及章节。跨行引文按整段匹配位置回填行号。
9. 最终保留 `result.json`、`paper_card.md`、`evidence_map.md/.csv`、`pages.jsonl`、`unverified.json`、`contract_report.json`。`status=success` 仅表示合同与引文机械核验通过，不等于科学结论经独立复现。

## 本地最小闭环

无 Agent 草稿时可运行 `run`，生成“extractive bootstrap”草稿并完成核验；该模式只用于解析冒烟测试，科学使用前必须人工或 Agent 审改：

```bash
python "$SKILL_ROOT/scripts/reading10.py" run \
  --case /path/to/case.json --pdf /path/to/paper.pdf \
  --work-dir /path/to/work --out-dir /path/to/output
```

已有经审阅草稿时加 `--draft /path/to/draft.json`。公开自测与正式提交资源分开；不得把正式测试输出打包进 Skill。

## 资源自查与打包

```bash
python "$SKILL_ROOT/scripts/reading10.py" preflight --skill-dir "$SKILL_ROOT"
python "$SKILL_ROOT/scripts/reading10.py" package \
  --skill-dir "$SKILL_ROOT" --out-dir /path/to/dist/outputs
```

资源预检强制检查 UTF-8、50 文件、单文件 500 KB、总量 2 MB、无符号链接及 frontmatter。运行预算内优先保存诚实的部分结果，再提高覆盖率。
