# lvyan-lawtext — 官方法律全文库

律言法律智能体（[lvyan-legal-agent](https://github.com/gzx5418/lvyan-legal-agent)）的
法律条款原始数据源仓库，作为 git submodule 接入。

## 数据来源

采集自 **国家法律法规数据库**（https://flk.npc.gov.cn/）。

## 目录结构

```
content/
├── 宪法/          # 宪法及宪法相关法
├── 法律/          # 全国人大及其常委会制定的法律
└── 司法解释/      # 最高法 / 最高检司法解释
```

每个 `.md` 文件是一部法律的完整 Markdown，含 YAML front matter：

```yaml
---
id: 2c909fdd678bf17901678bf6072e0221
title: 中华人民共和国XX法
author: 全国人民代表大会常务委员会          # 发布机关
date: '1999-06-28'                          # 发布日期
effective_date: '1999-12-20'                # 生效日期
status: 有效                                # 有效 / 已废止 / 未生效
group: 法律                                 # 宪法 / 法律 / 司法解释
categories: [宪法相关法, 法律]
---
```

律言 Agent 的 [version_resolver](https://github.com/gzx5418/lvyan-legal-agent/blob/main/src/lvyan/retrieval/version_resolver.py)
据此解析法规版本，支持请求级 `law_as_of_date` 过滤。

## 作为 submodule 接入

在律言 Agent 仓库根执行：

```bash
git submodule add https://github.com/gzx5418/lvyan-lawtext.git external/lvyan-lawtext
git submodule update --init --recursive
```

克隆主仓库时一并拉取数据：

```bash
git clone --recursive https://github.com/gzx5418/lvyan-legal-agent.git
```

## 许可与数据时效

- 法律法规原文属于公开数据，依《著作权法》第五条不适用著作权保护
- 本仓库仅做格式整理与版本管理，不主张任何原创权利
- 法律会持续修订，请通过 [国家法律法规数据库](https://flk.npc.gov.cn/) 核对最新版本
- `status` 字段基于采集时点，可能未反映最新废止/修订状态
