# Lucifer585-justin

我做能离线运行、并用测试和对照数据验证的 AI 原型。

长春工程学院 · 计算机科学与技术 · 大二

## 现在在做

[offline-rag-assistant](https://github.com/Lucifer585-justin/offline-rag-assistant) · V1.8 · 核对回答中的作品名、数值限定和引用出处。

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

**V1.8 的答后复核**

原文写“约 4 万平方米”，回答只说“4 万平方米”，引用正确，却把估计值说成了精确值。
新版会提示读者核对限定词、作品名和出处，保留原回答，提供可定位的候选原句。

我用 12 道自编的通知、说明和合同问题，各配一条正确回答和一条带错回答。
固定回放时，V1.7 检出 2/12 条问题，V1.8 检出 12/12 条，两版对 12 条正确回答均未误报。
再用本机模型实测这 12 题和 4 道库外题，两版正文和来源逐题相同，要点与引用同时通过的都是 9/12，仍有 2 道误拒。
这组小样本验证了复核提示的作用，实际答题准确率没有提升。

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
