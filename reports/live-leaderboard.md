# 实战预测模型排行榜（仅统计事前预测）

每个目标期号只统计一份开奖前封存、不可覆盖的预测。
历史遮蔽回测不计入以下任何实战统计。
可选 LLM 模型调用失败或跳过不算预测未命中。

| 模型标识 | 命中次数 | 有效预测次数 | 命中率 | 95% Wilson 置信区间 | 调用次数 | 不可用次数 |
|---|---:|---:|---:|---:|---:|---:|
| opencode/space-bunny-free | 3 | 3 | 100.00% | 43.8%–100.0% | 8 | 5 |
| opencode/muse-spark-1.3-contributor-free | 2 | 2 | 100.00% | 34.2%–100.0% | 24 | 22 |
| opencode/cat-jam-free | 1 | 1 | 100.00% | 20.7%–100.0% | 24 | 23 |
| opencode/nemotron-3-ultra-free | 5 | 6 | 83.33% | 43.6%–97.0% | 24 | 18 |
| opencode/longcat-2.5-preview-free | 4 | 5 | 80.00% | 37.6%–96.4% | 24 | 19 |
| random-control-v1 | 49 | 66 | 74.24% | 62.6%–83.3% | 66 | 0 |
| dtong-main10 | 49 | 67 | 73.13% | 61.5%–82.3% | 67 | 0 |
| opencode/deepseek-v4.1-flash-free | 5 | 7 | 71.43% | 35.9%–91.8% | 16 | 9 |
| frequency-30 | 45 | 67 | 67.16% | 55.3%–77.2% | 67 | 0 |
| opencode/nemotron-3.5-lightning-free | 6 | 9 | 66.67% | 35.4%–87.9% | 24 | 15 |
| xgboost | 43 | 67 | 64.18% | 52.2%–74.6% | 67 | 0 |
| lightgbm | 42 | 67 | 62.69% | 50.7%–73.3% | 67 | 0 |
| catboost | 41 | 67 | 61.19% | 49.2%–72.0% | 67 | 0 |
| ml-opencode-hybrid | 9 | 15 | 60.00% | 35.7%–80.2% | 24 | 9 |
| opencode-consensus | 9 | 15 | 60.00% | 35.7%–80.2% | 24 | 9 |
| opencode/mimo-v2.6-flash-free | 9 | 15 | 60.00% | 35.7%–80.2% | 24 | 9 |
| ensemble | 40 | 67 | 59.70% | 47.7%–70.6% | 67 | 0 |
| opencode/big-pickle | 8 | 14 | 57.14% | 32.6%–78.6% | 24 | 10 |
| kilo-consensus | 0 | 0 | — | — | 2 | 2 |
| kilo/cohere/north-mini-code:free | 0 | 0 | — | — | 2 | 2 |
| kilo/dots-studio/dots-3-note-preview:free | 0 | 0 | — | — | 2 | 2 |
| kilo/kilo-auto/free | 0 | 0 | — | — | 2 | 2 |
| kilo/liquid/lfm-3-1.7b:free | 0 | 0 | — | — | 2 | 2 |
| kilo/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free | 0 | 0 | — | — | 2 | 2 |
| kilo/nvidia/nemotron-3-ultra-550b-a55b:free | 0 | 0 | — | — | 2 | 2 |
| kilo/nvidia/nemotron-3.5-lightning:free | 0 | 0 | — | — | 2 | 2 |
| kilo/nvidia/nemotron-3.5-super-vl:free | 0 | 0 | — | — | 2 | 2 |
| kilo/openrouter/free | 0 | 0 | — | — | 2 | 2 |
| kilo/reflection/beam-free | 0 | 0 | — | — | 2 | 2 |
| ml-kilo-hybrid | 0 | 0 | — | — | 2 | 2 |
| opencode/step-5-preview-free | 0 | 0 | — | — | 24 | 24 |

已评分期数：**67**。
待开奖或待评分期数：**0**。

随机选择 3 个不同数字、至少命中开奖号中 1 个数字的理论基准：**65.7%**（假设开奖数字独立且均匀分布）。
不同模型的有效预测次数可能不同，尤其在样本很少时，不应直接把命中率排名视为模型优劣结论。
置信区间反映小样本带来的不确定性，不能单独证明模型有预测优势。
