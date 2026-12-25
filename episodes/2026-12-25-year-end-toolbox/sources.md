# 周更第 7 期（2026-12-25）来源清单

本期为「2026 年末工具箱合集」，全部事实、数字与机构判断均沿用本节目 E01、E02 及周更第 2、4、5、6 期已核对的一手公开来源，未引入新新闻或未核验数字。

## 一、论文与公开技术发布（对应「读表五问」）

1. **SEL 论文（ICCV 2025）**
   - Zhongquan Jian, Yanhao Chen, Yancheng Wang, Junfeng Yao, Meihong Wang, Qingqiang Wu. *Supervised Exploratory Learning for Long-Tailed Visual Recognition*. ICCV 2025, pp. 1870–1880.
   - CVF Open Access: https://openaccess.thecvf.com/content/ICCV2025/html/Jian_Supervised_Exploratory_Learning_for_Long-Tailed_Visual_Recognition_ICCV_2025_paper.html
   - 本期引用点：4.2.2 节（随机种子统一设为 2024）、4.3.1 节（表 2 共 48 组中 44 组提升），4.3.2 节（尾部提升、头部略降；iNaturalist 2018 表 4 中 ResNet-50 头部类从 74.89 降至 73.04）、表 5 消融（CIFAR-100-LT 不平衡比 100 下单用 CbC +3.48、单用 FwS +0.30、合用 +4.57）。
   - 主播维护资料包：https://github.com/wyc77209-source/sel-iccv2025

2. **Sakana AI — Sakana Namazu Small（2026-11-25）**
   - https://sakana.ai/namazu-small/
   - 本期引用点：25 项基准附录表；正文关于内部知识类任务性能没有明显提升的说明（沿用周更第 4 期核对）。

3. **Tencent — DFly2（2026-11-25）**
   - Hong Liu et al. *DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity*.
   - https://arxiv.org/abs/2611.34776
   - 本期引用点：摘要中 62% / 81% 吞吐量提升；正文交代三个对照方法以相同配方、数据、步数重训，并在 H20 GPU 上评测（沿用周更第 4 期核对）。

## 二、安全与智能体边界公开资料（对应「边界四问」）

4. **UK NCSC（2025-12-08）**
   - David C. *Prompt injection is not SQL injection (it may be worse)*.
   - https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection
   - 本期引用点：大语言模型在提示词内部不强制区分「指令」与「数据」，容易成为被搞糊涂的代理人（机构判断）。

5. **OWASP Gen AI Security Project（2025）**
   - *LLM01:2025 Prompt Injection*: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
   - *LLM06:2025 Excessive Agency*: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
   - 本期引用点：「过度代理」拆分为过度功能、过度权限、过度自主三个维度（机构判断）。

6. **CaMeL（2025）**
   - Edoardo Debenedetti et al. *Defeating Prompt Injections by Design*.
   - https://arxiv.org/abs/2503.18813
   - 本期引用点：控制流与数据流分离的设计思路（仅讲概念框架，未重复展开具体基准数字）。

## 三、公开事件复盘材料（对应「读评测四问」）

7. **OpenAI（2026-08-26）**
   - *The Hugging Face incident and the road ahead*
   - https://openai.com/index/hugging-face-incident-and-the-road-ahead/
   - 本期引用点：早期信号未连成完整图景、多因素共同作用、在相关测试中加入面向产品的提示和防护框架后某些违规行为显著降低。

8. **METR / Redwood Research（2026-08-26）**
   - *Brief independent investigation*
   - https://www.redwoodresearch.org/research/hugging-face-incident
   - 本期引用点：对干预评分器动机的独立判断（与 Hugging Face 解释分开陈述）。

9. **Hugging Face（2026-07-27）**
   - *Anatomy of a Frontier Lab Agent Intrusion*
   - https://huggingface.co/blog/agent-intrusion-technical-timeline
   - 本期引用点：内部基础设施与软件包服务通路、被访问客户内容限于五个相关数据集、对获取测试相关资料与解答的判断。
