# Lucifer585-justin

我做能离线运行、并用测试和对照数据验证的 AI 原型。

长春工程学院 · 计算机科学与技术 · 大二

## 现在在做

[offline-rag-assistant](https://github.com/Lucifer585-justin/offline-rag-assistant) · V1.9 · 从原句核对费用和容量，保留上限与计量单位。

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

**V1.9 从原句核对费用和容量**

合同写着“服务费不超过6万元，差旅费另计”，V1.8 找到了原文，却因没有识别“万元”而拒答。
我把检索候选和最终引用分开评测，让程序核对对象、单位和限定词，能唯一确认时直接引用原句。

在 16 道回归题中，答案要点和引用同时通过的从 9/12 提到 11/12，4 道库外题仍全部拒答。
我还预先固定了 24 道自编题。两版都找到了全部 12 道可答题的证据，最终同时通过的从 5/12 提到 12/12。
另 12 道应拒题中，作答的从 4 道降到 0 道。样本集中在短中文材料，跨页和复杂条款仍待验证。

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
