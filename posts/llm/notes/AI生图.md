---
date: 2026-12-13
---

# AI生图

## 背景

### 12月5日
和 Gemini Neon 讨论得知 modal.com 只需绑卡即赠送每月30刀的算力资源，且 1T 之内的存储不额外收取费用。虽然按 GPU 使用时间单价计算是 vast.ai 云服务器租聘方案的几倍，但从根本上解决了后者“空闲时存储空间计费”、“高网络延迟导致 Agent 难以使用”等问题。

### 12月6-7日

使用 gemini 写提示词，让 dsh 自动部署并测试了光辉系、Anima、QwenEdit等生图模型，以及ControlNet、超分细化等技术的效果，最终只花费了免费额度中的5刀。

使用 自然语言操控NanoBanana生成底图 + IL系 i2i Lora 重绘 + 2次 IL 系超分细化 + Inpaint Crop and Stitch 局部精修得到最终结果，效果意外的让我满意。

<ImageGallery :images="['/images/snow-mouse-girl-procedure/1-初始Gemini.jpg', '/images/snow-mouse-girl-procedure/2-Lora重绘.png', '/images/snow-mouse-girl-procedure/3-超分细化.png', '/images/snow-mouse-girl-procedure/4-第二次超分细化.png', '/images/snow-mouse-girl-procedure/5-局部修复.png']"/>

### 12月8日

补充学习了扩散生图及相关技术的基本原理，当时的学习内容可在[速查表](/posts/llm/reference/AI生图-知识速查)中查阅，进一步理解了各个关键参数的含义。

明白了之前为什么可以用 NovelAI 的 i2i 去洗掉 gpt-image-2 的噪点，且为什么参数要求比较苛刻。

### 12月10日

重新进行需求分析，确定了AI艺术创作方向，意识到 NAI 作为基础模型是完全合适的，补充了构图和摄影方面的知识。

> [!NOTE] 知识速查 - LLM生成
> [扩散模型、模型架构、提示词、采样参数与控制手段](/posts/llm/reference/AI生图-知识速查)
