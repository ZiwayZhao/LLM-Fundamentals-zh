# 大语言模型基础（LLM Fundamentals）

一本中文开源教材，系统讲解大语言模型的核心原理与工程实践。全书 14 章、255 页、106 幅 TikZ 精绘插图，关键术语采用中英双语标注。

## 目录

| 部分 | 章节 |
|------|------|
| **第一部分：基础** | 1. 神经网络基础 · 2. 数学工具 · 3. 分词（Tokenization） |
| **第二部分：模型架构** | 4. 现代 Transformer · 5. 混合专家模型（MoE） · 6. 推理优化 |
| **第三部分：训练与扩展** | 7. 缩放定律（Scaling Laws） · 8. GPU 与精度 · 9. 其他架构 · 10. 训练数据 · 11. 对齐与后训练 · 12. 并行计算 |
| **第四部分：应用** | 13. 评估（Evaluation） · 14. 多模态（Multimodality） |

## 致谢与来源

本教材的编写参考了以下两个优秀资源，在此致以诚挚的感谢：

### 1. Alisa's Book of LLMs

[Alisa's Book of LLMs](https://www.notion.so/Alisa-s-book-of-LLMs-9a6340c915f4831494cb0184250da07b) — 一份高质量的 LLM 学习笔记，涵盖从 Tokenization 到 RLHF 的完整知识体系。本教材的章节组织和部分内容讲解参考了该笔记。

### 2. Stanford CS336: Language Modeling from Scratch (Spring 2025)

[Stanford CS336](https://stanford-cs336.github.io/spring2025/) — 斯坦福大学 2025 春季课程，由 Percy Liang 和 Tatsunori Hashimoto 教授讲授。本教材的技术深度和部分数学推导受该课程启发。

## 编译

本教材使用 XeLaTeX 编译（需要 PingFang SC 字体）：

```bash
xelatex textbook.tex
xelatex textbook.tex  # 运行两次以生成正确的目录
```

## 许可证

本项目采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可证。

你可以自由地分享和改编本教材，但需要：
- **署名** — 标明原作者和来源
- **非商业性使用** — 不得用于商业目的
- **相同方式共享** — 如果你改编了本教材，需以相同许可证分发

## 作者

**Ziway** · 联系方式：微信 zzw041223
