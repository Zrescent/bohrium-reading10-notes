# 上游归属与许可

本作品代码采用 MIT License，见同目录 `LICENSE`。凡复用代码、规则表或模板，均在此登记。

| 上游项目 | 地址 | 使用的 commit | 许可证 | 复用方式（依赖/改写/参考） | 本作品改动 |
|---|---|---|---|---|---|
| Poppler | https://poppler.freedesktop.org/ | 本机 `pdftotext 26.02.0`；核对官方 `poppler-26.02.0.tar.xz` | GPL-2.0-or-later（外部程序；未复制源码） | 运行时调用 `pdftotext -bbox-layout`，不链接、不再分发 | 新增 XHTML 控制字符清理、坐标解析、阅读顺序与证据核验 |
| GROBID | https://github.com/grobidOrg/grobid | `523bb8e97f357e93682dc4eaa6d22faa8b5b93de` (`0.9.1`) | Apache-2.0 | 仅参考章节与页坐标的 provenance 设计；未复制代码 | 本题六字段、短引文硬校验与缺失/冲突状态 |
| Docling | https://github.com/docling-project/docling | `24b03bbd75eedc45e1213310b076401fe5dd40dd` (`v2.156.0`) | MIT | 仅参考页码 provenance 与超时降级；未复制代码 | 轻量逐页 JSONL、双栏重排和合同驱动结果 |
| PyMuPDF4LLM | https://github.com/pymupdf/pymupdf4llm | `c82fa6918d76125f6b5ae7f2358a9060dd498ee0` (`v0.3.4`) | AGPL-3.0 / 商业许可 | 仅参考“纵向重叠时左栏优先”的算法思想；未复制代码、未引入依赖 | 独立实现坐标排序、逐行定位与优化前后锚点对照 |

Poppler 许可核对来源为[官方发布包](https://poppler.freedesktop.org/poppler-26.02.0.tar.xz)：其中 `COPYING` 是 GPL Version 2，`utils/pdftotext.cc` 头部写明 “GPL version 2 or later”。

## 原则

1. 优先以依赖或参考的方式使用上游，不整包复制，避免许可证冲突与资源体积超限。
2. 复用 GPL/AGPL 代码时，本仓库整体许可证需相应调整，并在本文件说明。
3. 上游能力的边界与本作品新增能力必须分开陈述；评分中的“创新增益”只计本作品新增部分。
