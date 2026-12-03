# Name That LLM · Kaggle 公共榜 0.406

## 背景

[Name That LLM](https://www.kaggle.com/competitions/name-that-llm) 要求根据一段生成文本，在 18 个候选大模型中识别其来源。训练集有 2,699 条文本，来自 150 个不同提示词。评分指标 Balanced Accuracy 是各类别召回率的算术平均。

## 方法

四个分类分支都使用比赛标注数据训练。提取预测特征时只使用文本，提交用 ID 对齐。

| 分支 | 实现 | 融合权重 |
| --- | --- | ---: |
| 稀疏文风 | 对字符、词、词形和功能词 n-gram 做 TF-IDF，再训练线性 SVM | 26.67% |
| 冻结 Qwen3-8B-Base | 对中间层 token 表示做掩码平均池化和 L2 归一化，再训练线性 SVM | 26.67% |
| ModernBERT-base LoRA | 冻结预训练主干，训练 rank 8 的 LoRA 适配器及 18 类分类头 | 26.67% |
| 排版特征 | 提取 215 维统计特征，包括标点、句子长度、连接词、列表和拼写习惯，再训练带 L2 正则的多项逻辑回归 | 20% |

对每条样本，将每个分支的 18 类分数做 z-score 标准化。前三路等权平均后占最终分数的 80%，排版分支占 20%。取融合最高分对应的类别。

## 实验结果

| 方法 | Kaggle 公共榜 | 按 prompt_id 分组的五折 OOF |
| --- | ---: | ---: |
| 三路等权基线 | 0.394 | 0.4171 |
| 加入排版特征 | **0.406** | **0.4308** |
| 提升 | +0.012 | +0.0137 |

同一提示词的全部样本进入同一折。使用每条训练样本各自的折外预测计算整体 Balanced Accuracy。新方案在 5 折中有 4 折提升。逐折分数和各类别召回率变化见 [验证结果](typographic_style_metrics.json)。0.406 为团队记录的公共榜成绩。隐藏测试标签由 Kaggle 管理。

## 复现方式

1. 从本仓库下载 [提交版 Notebook](name-that-llm-qwen-lora-typography.ipynb)，在 Kaggle Notebook 编辑器中通过 **File → Import Notebook** 导入。Notebook 的代码单元是完整源码。
2. 通过 **Add Input** 挂载 [官方比赛数据](https://www.kaggle.com/competitions/name-that-llm/data)、[Qwen3-8B-Base V1](https://www.kaggle.com/models/qwen-lm/qwen-3/transformers/8b-base/1) 和含有 ModernBERT-base 权重与 tokenizer 的输入。原运行使用 `ppp0317/notebookc41a9c3ba5` 输出的 `modernbert-base` 目录。没有该 Notebook 的访问权限时，可准备 [Answer.AI 的 ModernBERT-base](https://huggingface.co/answerdotai/ModernBERT-base) 到自己的 Kaggle 输入，并将代码里的 `MODERNBERT_BASE` 改为实际挂载目录。原快照的权重修订号没有记录。
3. 选择 **GPU T4 ×2**，关闭 Internet，选择 **Save Version → Save & Run All**。Notebook 会在全部官方训练文本上重新训练各分类分支，写出 `/kaggle/working/submission.parquet`，包含 `id` 和 `model` 两列。
4. 在成功版本的 **Output** 选择 `submission.parquet` 并提交该 Notebook 版本。Kaggle 会替换为隐藏测试集重新运行并评分。公开预览仅有少量测试行，代码会额外处理 4,000 条训练文本测吞吐量，输出只包含实际测试 ID。

[原 Kaggle 运行版本（账号可见）](https://www.kaggle.com/code/ppp0317/fork-of-fork-of-notebookf21d8c07a3?scriptVersionId=377425744)
