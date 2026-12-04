# 阅读10复核与交接

2026-12-04

测试把数字 `123` 和字符串 `"123"` 指向同一页的同一段原文。旧版两条都通过，修订后仅字符串通过，数字输入被标为 `invalid_quote_type`，行号为空。

12 项单元测试和公开 PDF 集成通过。BERT 审阅样例核回 12/12，中文论文 6/6。DeepSeek-R1 的 86 页重新抽取后，原有草稿的 86/86 条锚点可核回。单页扫描件进入 `no_text_layer` 降级流程。原文匹配仍需配合人工审阅概括是否忠实。

## 复跑

1. 将 [源码包](submission-source.zip) 解压到 `submission/`，将 [测试包](verification-tests.zip) 解压到它的上级目录。准备 Python 3.11 和 Poppler，并确认 `pdftotext` 与 `pdftoppm` 在 PATH 中。
2. 从公开来源下载 [BERT](https://arxiv.org/pdf/1810.04805) 和[中文论文](https://crad.ict.ac.cn/cn/article/pdf/preview/10.7544/issn1000-1239.202220649.pdf)，分别保存为 `tests/data/bert.pdf` 和 `tests/data/cardinality-chinese.pdf`。
3. 在上级目录运行以下命令。

```text
python -X utf8 -B tests/run_all.py --require-public
python -X utf8 -B submission/scripts/reading10.py preflight --skill-dir submission
```

官方 dry-run 和固定案例评分等待本版本复验。若准备提交，需让官方 dry-run 指向本次解压的源码，并记录实际使用的轨迹。
