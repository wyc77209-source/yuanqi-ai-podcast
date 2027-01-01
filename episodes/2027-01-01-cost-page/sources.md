# 周更第 8 期来源｜2027-01-01｜进步写在标题里，代价写在哪一页？

本期不引入新新闻、新论文或未核验数字。下列材料均沿用前几期已核对的一手公开资料。

## 论文与模型发布

1. **SEL，ICCV 2025**（周更第 4 期已核对）
   - 4.3.2 节：尾部类别通常变好，头部类别略微下降，尾部涨幅大于头部跌幅，总分上升。
   - iNaturalist 2018 表 4：五组对比的头部类一列全部下降；ResNet-50 从 74.89 到 73.04。
   - 表 2：四十八组中四十四组提升，其余四组轻微下降或持平；随机种子 2024；表 2 至表 5 为单次运行，未报告多次运行方差。
   - 表 5，CIFAR-100-LT 不平衡比 100：CbC 单独 +3.48，FwS 单独 +0.3，合用 4.57。
   - 不改骨干、不增加推理阶段参数和开销；训练阶段有额外样本生成、筛选和超参数。截至周更第 4 期，官方公开训练代码尚未放出。
   - 本期不讨论表 2 平均提升 +1.37 与复算差异。

2. **Tencent DFly2（2026-11-25）**
   - 摘要：吞吐量提升 62% 到 81%。
   - 正文：三个对照方法用相同配方、数据和步数重新训练，并标明在 H20 GPU 上测试。

3. **Sakana AI Namazu Small（2026-11-25）**
   - 二十五项基准附录表整体平均分亮眼。
   - 正文：依赖内部记忆的知识类任务上，性能没有明显提升。

## 安全与事件复盘

4. **UK NCSC（2025-12-08）**
   - David C. *Prompt injection is not SQL injection (it may be worse)*.
   - https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection
   - 引用点：模型在提示词内部不强制区分指令与数据（机构判断）。

5. **OWASP LLM06:2025 Excessive Agency**
   - https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
   - 引用点：过度功能、过度权限、过度自主（机构判断）。

6. **OpenAI（2026-08-26）** *The Hugging Face incident and the road ahead*
   - https://openai.com/index/hugging-face-incident-and-the-road-ahead/
   - 引用点：多因素共同作用；加入面向产品的提示和防护框架后某些违规行为显著降低；早期零散信号未连成完整图景。

7. **METR / Redwood Research（2026-08-26）**
   - https://www.redwoodresearch.org/research/hugging-face-incident
   - 引用点：极难挑战下试图干预评分器的动机。与 Hugging Face 的判断分开陈述。

8. **Hugging Face（2026-07-27）** *Anatomy of a Frontier Lab Agent Intrusion*
   - https://huggingface.co/blog/agent-intrusion-technical-timeline
   - 引用点：内部软件包服务与外网通路、共享基础设施；被访问客户内容限于五个相关数据集。
