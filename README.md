# Lucifer585-justin

我做能离线运行、并用测试和对照数据验证的 AI 原型。

长春工程学院 · 计算机科学与技术 · 大二

## 现在在做

[offline-rag-assistant](https://github.com/Lucifer585-justin/offline-rag-assistant) · V2.1 · 核对密集 PDF 中跨页的金额、适用条件和生效日期。

## 技术栈

| 用途 | 已在项目中使用 |
| --- | --- |
| 本地服务与存储 | Python、Flask、SQLite |
| 模型推理 | Ollama、Qwen2.5-Coder 7B |
| 文档检索 | BGE-M3、BM25、NumPy、RRF 排序融合 |
| 网页交互 | JavaScript、Tailwind CSS |
| 测试与评测 | unittest、固定题集、版本对照实验 |

## 代表项目

### [Offline RAG Assistant](https://github.com/Lucifer585-justin/offline-rag-assistant)

![本地合同问答，展示付款次数的计算、引用编号和依据原句](https://raw.githubusercontent.com/Lucifer585-justin/offline-rag-assistant/main/docs/ui.png)

合同只写了“分两期付款，每期支付三次”，问总共付几次，怎样让读者核实答案？
我做的离线文档助手能在本机解析 PDF、Markdown 和纯文本，融合向量与关键词检索结果，
再检查候选片段能否支持回答。图中的 **6 次** 由程序计算。点击引用，就能核对原文中的“两期”和“每期三次”。

**V2.1 跨页核对费用和生效日期**

第 8 页写服务费 5 万元，第 18 页改为 3 万元，第 19 页才写明 4 月 1 日起生效。3 月 30 日该付多少？
我让程序在同一份 PDF 中补查原条款和紧邻的续文，按日期选出 **5 万元**，并给出三处引用。

我在开发前固定了两份自编的 24 页文本 PDF，一份用于开发，一份留出验证。
留出组 16 题中，两版首轮都只找齐了 4/8 道可答题的原文。答案和引用同时正确的从 V2.0 的 1/8 提高到 V2.1 的 8/8。
另 8 道应拒题中，误答从 4 次降至 0 次。中位耗时从 91.60 增至 95.31 毫秒。样本版式相似，真实合同的表现仍待验证。

**此前的检索实验**

我用 124 道回归题比较两个版本，又用 20 篇新文档和 10 篇库外文档组成了 50 道留出题。

| 答案要点和引用都通过 | V1.6 | V1.7 |
| --- | ---: | ---: |
| 回归集的 92 道可答题 | 72 | 75 |
| 留出集的 40 道可答题 | 33 | 32 |

留出集少通过的一题把“清代”写成了“清朝”。原评分保留了这处扣分。
两个版本都拒答了全部 42 道缺少依据的题。新文档上的整体提升仍待验证。

[查看评测方法、复现命令和已知限制](https://github.com/Lucifer585-justin/offline-rag-assistant#readme)

## 联系

[GitHub · Lucifer585-justin](https://github.com/Lucifer585-justin)

[邮箱 · luxifa588@qq.com](mailto:luxifa588@qq.com)
