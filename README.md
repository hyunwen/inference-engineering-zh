# Inference Engineering（中文版）

本项目为《**Inference Engineering**》（作者：Philip Kiely，出版方：Baseten Books）的**中文翻译版**，提供**纯中文 EPUB 电子书**与**静态 HTML 网页阅读器**。

> **支持正版原著**
> 原著官方网站：**[https://www.baseten.co/inference-engineering/](https://www.baseten.co/inference-engineering/)**
> 本仓库仅提供中文译本用于学习与技术交流，**请大家前往官方页面支持原著**（获取官方正版电子书 / 纸质书及相关资源）。

---

## 仓库内容

- `Inference Engineering (中文版).epub`：纯中文 EPUB 电子书，完整保留原书插图、图表、表格、交叉引用链接与目录层级，适配 Apple Books、微信读书、Calibre、Kindle 等阅读器。
- `web/`：配套的静态 HTML 在线阅读网站（基于同一份中文译本构建），支持：
  - 完整层级目录导航与目录关键词搜索
  - 章节内锚点跳转与上一章 / 下一章快捷键（`←` / `→`）
  - `A-` / `A+` 字号调节与浅色 / 护眼米黄 / 深色三种阅读主题
  - 插图点击放大预览（Lightbox）与自动记住上次阅读进度

## 翻译说明

为保证技术表达的准确性与工程可读性，本书采用**“中文正文 + 英文专业术语保留”**的翻译原则：
- 正文叙述、概念解释、章节说明、图表注释及目录结构均翻译为流畅的简体中文；
- AI / 推理系统 / GPU 硬件领域专业术语保留英文原文（例如 `Inference`、`Prefill`、`Decode`、`KV cache`、`Batching`、`Quantization`、`Speculative Decoding`、`Disaggregation`、`Tensor Parallelism`、`Expert Parallelism`、`CUDA`、`Kernel Fusion`、`vLLM`、`SGLang`、`TensorRT-LLM`、`FlashAttention`、`TTFT`、`TPOT` 等），便于与一线论文、源码和开源引擎文档保持一致。

## 全书目录概览

- **前言（Preface）**
- **第 0 章 - Inference**：Inference 技术栈三层架构（Runtime、Infrastructure、Tooling）
- **第 1 章 - 基础知识（Prerequisites）**：规模化与专业化、AI 应用特征、模型选择与评估、Latency 与 Throughput 指标（TTFT、TPOT、TPS）
- **第 2 章 - 模型（Models）**：神经网络与 Matmul、LLM Inference 机制（Transformer、Attention、MoE）、图像与视频生成模型、Ops:Byte Ratio 与 Arithmetic Intensity 瓶颈分析、Attention 优化
- **第 3 章 - 硬件（Hardware）**：GPU 架构（Compute、HBM 与缓存）、Hopper / Ada Lovelace / Blackwell / Rubin / Grace-Vera 代际演进、Multi-GPU 与 MIG 实例、数据中心加速器与本地 Inference
- **第 4 章 - 软件（Software）**：CUDA Kernel 与 Kernel Fusion、PyTorch / ONNX Runtime / TensorRT / Transformers / Diffusers、三大 Inference 引擎（vLLM、SGLang、TensorRT-LLM）、NVIDIA Dynamo 与性能基准测试 / Profiling
- **第 5 章 - 核心技术（Techniques）**：Quantization（数值格式、QAT / PTQ 与质量评估）、Speculative Decoding（Draft-Target、Medusa、EAGLE、N-gram / Lookahead）、KV Cache 与 Prefix Caching、Model Parallelism（TP / EP / 多节点）、Prefill-Decode Disaggregation
- **第 6 章 - 多种模态（Modalities）**：Vision Language Models（VLM）、Embedding 模型、ASR、TTS、图像生成与视频生成模型的 Inference 优化
- **第 7 章 - 生产部署（Production）**：容器化与 NIMs、Autoscaling 与 Cold Start、多云容量管理与可靠性、零停机部署与可观测性、客户端优化与生产实践
- **附录 A - Inference 术语表**
- **附录 B - 推荐阅读**（架构、开发者工具、前沿开源模型、GPU 基础设施、Inference 优化研究、智能评估）

## 本地或在线阅读方式

### 方式一：阅读 EPUB 电子书
直接下载仓库中的 `Inference Engineering (中文版).epub`，使用任意 EPUB 阅读器打开即可。

### 方式二：使用 HTML 网页阅读器
1. **本地启动 HTTP 服务**（推荐）：
   ```bash
   cd web
   python -m http.server 8765
   ```
   然后在浏览器访问 `http://localhost:8765/`。
2. **直接打开**：也可以直接在浏览器中双击打开 `web/index.html`。
3. **部署到 GitHub Pages**：将仓库推送到 GitHub 后，在仓库 `Settings -> Pages` 中选择分支根目录（访问 `/web/`）或将 `web/` 目录设为发布源即可在线阅读。

## 版权声明

原书《*Inference Engineering*》版权归 **Baseten Labs, Inc.** 与作者 **Philip Kiely** 所有（`Copyright © 2026 Baseten Labs, Inc`，ISBN: `979-8-9943597-3-0`）。

本中文翻译版本仅用于个人学习与技术交流，禁止用于任何商业用途。请访问原著官网 [https://www.baseten.co/inference-engineering/](https://www.baseten.co/inference-engineering/) 支持正版原著。如版权方认为本仓库内容存在不妥，请联系移除。
