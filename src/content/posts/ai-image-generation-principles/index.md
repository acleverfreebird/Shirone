---
title: 'AI生成图片的原理：从扩散模型到Stable Diffusion'
author: 'freebird2913'
published: 2025-10-25
description: '按技术演进顺序梳理 AI 图像生成的主要模型：GANs、VAEs、扩散模型（DDPM/DDIM/Stable Diffusion）与 Transformer 混合架构，附核心公式、伪代码和优缺点对比。'
image: ''
tags: ['AI', '人工智能', '图像生成', 'Stable Diffusion', '扩散模型', '深度学习']
category: 'AI技术'
draft: false
lang: 'zh-CN'
excerpt: '按演进顺序梳理 GANs、VAEs、扩散模型与 Transformer 在图像生成中的核心原理、公式和各自局限。'
keywords: ['AI绘画', '图像生成', 'Stable Diffusion', '扩散模型', 'DALL-E', 'Midjourney', '深度学习', '神经网络']
readingTime: 15
series: 'AI与编程'
seriesOrder: 2
---

AI 生成图片的核心思路并不神秘：让模型在海量图像数据（如 ImageNet、LAION-5B）上学习图像的统计分布，再从随机噪声或文本描述出发，逐步采样、还原出结构化的画面。

从 2014 年的生成对抗网络（GANs）、变分自编码器（VAEs），到后来成为主流的扩散模型（Diffusion Models）与 Transformer 混合架构，图像生成技术走过了从“能画出轮廓”到“可控生成高细节画面”的过程。下面按技术演进顺序，梳理这几类模型的数学原理、训练方式和各自优劣。

### 生成对抗网络（GANs）
GANs 由 Ian Goodfellow 在 2014 年提出，是最早能生成较高质量图像的模型之一。它的思路是让两个神经网络互相对抗：生成器（Generator）负责造假图，判别器（Discriminator）负责挑真假。

#### 架构与工作原理
- 生成器接收随机噪声向量 \( z \sim \mathcal{N}(0, I) \)，输出合成图像 \( G(z) \)，目标是让样本分布尽量贴近真实数据。
- 判别器接收真实图像 \( x \) 或生成图像 \( G(z) \)，输出概率 \( D(x) \) 或 \( D(G(z)) \)，本质上是一个二分类器。
- 训练过程是一个最小最大博弈，目标函数为：
  \[
  \min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}}[\log D(x)] + \mathbb{E}_{z \sim p_z}[\log (1 - D(G(z)))]
  \]
  判别器尽量把真图和假图区分开，生成器尽量让判别器分不出来。两者交替更新，理想状态下会收敛到纳什均衡：生成图和真图难以区分，判别器准确率接近 50%。

#### 训练过程与挑战
- **初始阶段**：生成器输出明显假图像，判别器易区分。
- **迭代改进**：通过反向传播，生成器基于判别器反馈调整权重，提高逼真度。
- **伪代码**：
  ```
  for number of training iterations do
      for k steps do  // Update discriminator
          Sample minibatch of m noise samples {z^(1), ..., z^(m)} from noise prior p_g(z)
          Sample minibatch of m examples {x^(1), ..., x^(m)} from data generating distribution p_data(x)
          Update the discriminator by ascending its stochastic gradient:
              ∇_θ_d (1/m) Σ [log D(x^(i)) + log(1 - D(G(z^(i))))]
      end for
      Sample minibatch of m noise samples {z^(1), ..., z^(m)} from noise prior p_g(z)
      Update the generator by descending its stochastic gradient:
          ∇_θ_g (1/m) Σ log(1 - D(G(z^(i))))
  end for
  ```
- 常见问题是模式崩溃（生成器只反复输出有限几种样本）和训练不稳定，通常需要 Wasserstein 损失或谱归一化等技巧来缓解。但在小数据集上，GANs 的数据利用效率比扩散模型更高。

#### 应用与变体
GANs 常见于人脸生成（StyleGAN）、图像翻译（CycleGAN）和超分辨率。DCGAN 等变体引入卷积层后，图像质量有明显改善。下面是几种常见变体的对比：

| 变体     | 关键创新              | 应用示例          | 优势                  | 局限性                |
|----------|-----------------------|-------------------|-----------------------|-----------------------|
| DCGAN   | 卷积网络             | 基本图像生成     | 高效卷积处理         | 模式崩溃风险         |
| WGAN    | Wasserstein距离      | 稳定训练         | 减少梯度消失         | 计算开销增加         |
| StyleGAN| 风格注入             | 高分辨率人脸     | 精细风格控制         | 训练时间长           |
| BigGAN  | 大规模训练           | 类条件生成       | 高多样性             | 需要海量数据         |

GANs 给图像生成打下了基础，不过在生成多样性和训练稳定性上不如扩散模型，后来逐渐被替代了一部分。

### 变分自编码器（VAEs）
VAEs 由 Diederik P. Kingma 和 Max Welling 在 2013 年提出。和 GANs 的对抗训练不同，它走的是概率框架路线，重点在于学出一个连续、压缩的潜在空间。

#### 架构与工作原理
- 编码器把输入图像 \( x \) 映射到潜在分布参数 \( \mu \) 和 \( \log \sigma^2 \)，即 \( q_\phi(z|x) = \mathcal{N}(\mu, \sigma^2 I) \)。
- 采样时使用重参数化技巧 \( z = \mu + \epsilon \cdot \sigma \)（其中 \( \epsilon \sim \mathcal{N}(0, I) \)），这样梯度才能顺利反向传播。
- 解码器从 \( z \) 重建图像 \( \hat{x} \)，分布为 \( p_\theta(x|z) \)。
- 生成新图时，直接从先验 \( p(z) = \mathcal{N}(0, I) \) 采样 \( z \)，再交给解码器输出即可。

#### 损失函数
总损失为证据下界（ELBO）：
\[
\mathcal{L} = \mathbb{E}_{q_\phi(z|x)}[\log p_\theta(x|z)] - D_{KL}(q_\phi(z|x) \| p(z))
\]
- 重建损失：测量\( x \)与\( \hat{x} \)相似度（如BCE损失）。
- KL散度：正则化潜在分布接近标准高斯，确保空间结构化。对于高斯分布，KL有闭形式：
  \[
  D_{KL}(q(z|x) \| p(z)) = \frac{1}{2} \sum_j (1 + \log \sigma_j^2 - \mu_j^2 - \sigma_j^2)
  \]


#### 训练与生成
训练直接用随机梯度下降优化 ELBO。生成时从先验采样，也可以在潜在空间里做线性插值。缺点是重建损失倾向于输出“平均样本”，所以直接生成的图往往偏模糊。
- **伪代码**：
  ```
  for each minibatch do
      Encode x to μ, σ
      Sample ε ~ N(0, I)
      z = μ + σ * ε  // Reparameterization
      Decode z to reconstruct x_hat
      Compute reconstruction loss + KL divergence
      Backprop and update θ, φ
  end for
  ```


#### 应用与扩展
VAEs 常用于图像合成、异常检测和数据增强。像 \(\beta\)-VAE 这类扩展会调整 KL 散度的权重，让潜在空间的维度更加解耦。

| 方面       | 描述                       | 示例应用          |
|------------|----------------------------|-------------------|
| 潜在空间   | 连续，便于插值和变异       | 图像变异生成     |
| 训练       | 稳定，无对抗               | 大规模数据集     |
| 输出       | 多样，但分辨率较低         | 压缩与重建       |

早期版本的 DALL·E 也用了 VAE 来做离散图像表示。

### 扩散模型（Diffusion Models）
扩散模型是目前 AI 生图的主流路线，Stable Diffusion 和 DALL·E 2 都基于它。这一方向由 Jonathan Ho 等人在 2020 年的 DDPM（Denoising Diffusion Probabilistic Models）论文中推动起来。

#### 架构与工作原理
- 前向过程：给真实图像 \( x_0 \) 一步步加高斯噪声，经过 \( T \) 步后变成近似纯噪声 \( x_T \sim \mathcal{N}(0, I) \)。单步转移为：
  \[
  x_t = \sqrt{1 - \beta_t} x_{t-1} + \sqrt{\beta_t} \epsilon, \quad \epsilon \sim \mathcal{N}(0, I)
  \]
  也可以写成闭形式直接采样任意时刻：\( x_t = \sqrt{\bar{\alpha}_t} x_0 + \sqrt{1 - \bar{\alpha}_t} \epsilon \)。
- 反向过程：训练一个神经网络（通常是 U-Net）来预测噪声 \( \epsilon_\theta(x_t, t) \)，然后一步步去噪还原：
  \[
  x_{t-1} = \frac{1}{\sqrt{\alpha_t}} \left( x_t - \frac{1 - \alpha_t}{\sqrt{1 - \bar{\alpha}_t}} \epsilon_\theta(x_t, t) \right) + \sigma_t z
  \]
  其中 \( \alpha_t = 1 - \beta_t \)，\( \bar{\alpha}_t = \prod \alpha_s \)。
- 条件生成：把文本嵌入（比如 CLIP 编码）接进去，用来引导每一步去噪的方向。

#### 训练过程
使用简化损失：
\[
L = \mathbb{E}_{x_0, \epsilon, t} \left[ \| \epsilon - \epsilon_\theta(x_t, t) \|^2 \right]
\]
训练于大型数据集，U-Net捕捉空间层次。变体如DDIM加速推理，减少步数至50步。
- **伪代码**：
  ```
  repeat
      x_0 ~ q(x_0)
      t ~ Uniform({1, ..., T})
      ε ~ N(0, I)
      Take gradient descent step on ||ε - ε_θ(√(ᾱ_t) x_0 + √(1 - ᾱ_t) ε, t)||^2
  until converged
  ```


#### 挑战与优化
扩散模型最大的麻烦是推理算力开销大，需要反复跑很多步去噪。常见的改进集中在噪声调度（如余弦调度）和采样策略（如 DDIM）上。几种变体的区别如下：

| 变体 | 特点              | 优势             | 局限性           |
|------|-------------------|------------------|------------------|
| DDPM | 马尔可夫链       | 高质量           | 采样慢           |
| DDIM | 非马尔可夫       | 更快推理         | 略低多样性       |
| SMLD | 分数匹配         | 连续时间采样     | 复杂实现         |

应用包括文本到图像、图像编辑和视频生成。

### Transformer 在图像生成中的作用
Transformer 把图像当成序列来处理，靠自注意力捕捉像素或图像块之间的依赖。最早提出的是 Vaswani 等人，后来 Vision Transformer（ViT）把它成功搬到了视觉领域。

#### 原理与架构
- 图像 Transformer 会把像素或图像块序列化，加上位置编码；为了控制计算量，有时会把自注意力限制在局部块（1D 或 2D）内。
- 自注意力通过查询（Query）、键（Key）、值（Value）计算各部分之间的关系，适合做自回归生成。
- 做条件生成时，通常由编码器处理文本提示，解码器生成对应的图像表示。

#### 与其他模型整合
在 Stable Diffusion 里，Transformer 主要用来编码文本提示，指导扩散模型去噪；在 ViT 里，图像被切成 patch 当成 token 处理。它擅长建模长距离依赖，但参数量和计算量也更容易膨胀。常见变体如下：

| 模型       | 关键特征                  | 生成应用              | 优势                  |
|------------|---------------------------|-----------------------|-----------------------|
| ViT       | 补丁嵌入+位置编码         | 图像分类到生成        | 全局依赖捕捉         |
| Swin      | 移位窗口                  | 高分辨率生成          | 高效计算             |
| DeiT      | 知识蒸馏                  | 数据高效生成          | 减少数据需求         |
| iGPT      | 自回归像素预测            | 文本到图像            | 多模态整合           |

这类模型用于超分辨率和条件生成时，在似然和画质上比早期的 PixelCNN 更好。

### 混合架构与优化方向
- 混合模型：比如 DALL·E 结合了 VAE 和扩散模型，既保留画质又降低计算量；TransGAN 则把 Transformer 和 GANs 结合在一起来改善训练稳定性。
- 训练与推理优化：谱归一化、注意力改进和模型蒸馏都能降低算力消耗。
- 统一框架：随机微分方程（SDEs）把不同扩散变体统一到连续时间采样框架下；CLIP 这类多模态模型则把视觉和文本对齐到了同一个空间。

### 近期演进与落地挑战
近期的模型（如 Flux、Stable Diffusion 3）采用矫正流（Rectified Flow）和 MMDiT 等架构，在文字渲染、手部结构和高分辨率细节上改善明显。当前主要的演进方向集中在几点：
- 少步与实时生成：通过一致性蒸馏、流匹配等方法把采样步数压到几步以内，支撑交互式编辑。
- 算力与显存优化：通过量化、蒸馏和轻量化潜空间降低本地推理门槛。
- 内容溯源与合规：训练数据版权争议、生成水印标识以及偏见控制依然是落地时绕不开的问题。

## 参考资料
- [AI Image Generation, Explained.](https://www.altexsoft.com/blog/ai-image-generation/)
- [Understanding AI Image Generation: Models, Tools, and Techniques](https://www.digitalocean.com/community/tutorials/understanding-ai-image-generation-models-tools-and-techniques)
- [How AI Image Generation Works: A Technology Crash Course](https://artsmart.ai/blog/how-ai-image-generation-works/)
- [Tutorial on Diffusion Models for Imaging and Vision](https://arxiv.org/abs/2403.18103)
- [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239)
- [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114)
- [Variational Autoencoders: How They Work and Why They Matter](https://www.datacamp.com/tutorial/variational-autoencoders)
- [Generative Adversarial Networks](https://arxiv.org/abs/1406.2661)
- [A Comprehensive Study of Vision Transformers in Image Classification Tasks](https://arxiv.org/abs/2312.01232)
- [The two models fueling generative AI products: Transformers and diffusion models](https://www.gptechblog.com/generative-ai-models-transformers-diffusion-models/)
- [The 2025 AI Index Report](https://hai.stanford.edu/ai-index/2025-ai-index-report)
- [The current state of AI image generation (early 2025)](https://www.getadigital.com/blog/the-current-state-of-ai-image-generation-as-of-early-2025)
- [Welcome to State of AI Report 2025](https://www.stateof.ai/)
- [Generative AI results depend on user prompts as much as models](https://mitsloan.mit.edu/ideas-made-to-matter/study-generative-ai-results-depend-user-prompts-much-models)
- [2025 AI Image Generation Trends: The Next Frontier](https://tripleareview.com/ai-image-generation-trends/)