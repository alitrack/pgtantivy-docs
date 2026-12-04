---
title: 基准
weight: 1
---

# 基准

以下数字复录自仓库 README（基准工具在 `tests/bench_*.py`，10 万行中文语料，recall 真值方法在 `tests/bench_recall.py`）。

| 指标 | pgtantivy | PG FTS ('simple' + GIN) |
|:---|:---|:---|
| 索引构建（10 万行） | **1.09 s** | 3.16 s |
| 热查询延迟 | 3.1 ms | 0.5 ms\* |
| 中文 recall@10 | **9/9 = 1.00** | **0/50 命中** |

\* PG 之所以「快」，是因为整句成词让每条查询都退化成唯一键探测、零有效命中——这是能力差距，不是性能竞赛。

## 共享索引传输方式实测

基于 231 KB / 1 万文档 bundle、单词项查询（[alitrack/pgtantivy-s3dir-spike](https://github.com/alitrack/pgtantivy-s3dir-spike)）：

| 方式 | 每次读取拉取字节 | 延迟 |
|:---|:---|:---|
| 方式 1 —— 整包下载 | bundle 的 100% | 基线 |
| 方式 2 —— S3 range-read，冷读 | **23.2%**（24 次 range-GET） | — |
| 方式 2 —— S3 range-read，热读 | **~1%** | **降低 7.6 倍** |

方式 2 的真实风险是冷读 RTT（N 次 range-GET = N 个往返）；`pgtantivy_load_s3` 用 manifest 长度缓存 + 可选 `warm_terms` 预取来缓解。
