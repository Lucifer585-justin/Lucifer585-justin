# Lucifer585-justin

我做能离线运行、并用测试和对照数据验证的 AI 原型。

长春工程学院 · 计算机科学与技术 · 大二

## 现在在做

[offline-rag-assistant](https://github.com/Lucifer585-justin/offline-rag-assistant) · V2.0 · 跨页核对 PDF 原条款和变更条款，回答可追溯到两处原文。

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

**V2.0 跨页核对合同变更**

第 8 页写服务费 10 万元，第 76 页的补充协议改成了 6 万元。现在该付多少，依据在哪两页？
我让程序在命中的 PDF 内补查同一对象和字段，核对单位、计费周期和变更措辞。回答同时引用两页。

我预先固定了两份自编的 100 页文本 PDF，一份用于开发，一份留出验证。
留出组 16 题中，V1.9 和 V2.0 都找齐了 8 道可答题的证据，答案和引用同时通过的从 2/8 提高到 8/8。
另 8 道应拒题两版都拒答了。样本文字稀疏，目前只验证了部分费用和容量，跨文件修订仍可能漏判。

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
