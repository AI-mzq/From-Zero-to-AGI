# 03_扩散模型基础

扩散模型通过学习受噪声扰动数据的恢复规律，逐步把随机输入转成样本。训练时有原始数据作为监督，生成时从新的随机状态出发。

## 核心知识点地图

| 知识点 | 核心含义 |
| --- | --- |
| 前向加噪 | 按已知规则扰动训练数据 |
| 时间与噪声水平 | 标识当前信号和噪声的比例 |
| 预测目标 | 噪声、干净样本、v 或 Score |
| 反向生成 | 根据模型预测迭代更新状态 |
| 潜空间扩散 | 在编码表示上完成扩散，再解码 |

## 前向过程为什么可训练

以 DDPM 的方差保持加噪为例，原始样本为 $x_0$，某个时间步的样本可直接构造为：

```math
x_t = \sqrt{\bar\alpha_t}\,x_0
    + \sqrt{1-\bar\alpha_t}\,\epsilon,
\qquad \epsilon \sim \mathcal N(0,I)
```

$\bar\alpha_t$ 是累计信号保留系数。时间步越靠近高噪声端，原图信息通常越弱。

训练时可随机抽取一个时间步并直接构造 $x_t$，不必每次从头模拟完整加噪链。前向加噪规则通常预先设定，需要学习的是恢复所需的预测。

## 去噪网络预测什么

| 目标 | 含义 |
| --- | --- |
| $\epsilon$ 预测 | 估计构造带噪样本时加入的噪声 |
| $x_0$ 预测 | 估计对应的干净样本 |
| v 预测 | 估计由信号与噪声构成的特定线性组合 |
| Score 预测 | 估计当前噪声水平下对数概率密度对输入的梯度 |

沿用上面的方差保持定义，一种常见的 v 目标是：

```math
v_t = \sqrt{\bar\alpha_t}\,\epsilon
    - \sqrt{1-\bar\alpha_t}\,x_0
```

在给定噪声参数化、相关系数非零时，可以在这些预测之间换算，但训练权重、数值稳定性和误差影响可能不同。不能只换一个输出标签，就假定得到相同训练效果。

扩散中的 v 参数化也不能仅凭名称等同于流匹配的速度场，必须核对各自路径与定义。[调度器配置](https://huggingface.co/docs/diffusers/api/schedulers/ddpm) 需要与训练目标匹配。

## 反向过程如何得到新样本

```text
随机噪声 → 模型预测 → 按采样规则更新 → … → 生成样本
```

一次预测通常不足以得到最终结果。采样器根据当前状态、时间和模型输出计算下一状态，有些方法还会加入随机项。

生成不是把训练时某张图的噪声精确撤销。模型从新噪声出发，利用所学分布产生样本；它通常不知道这个随机输入“原来对应哪张图”。

[Score SDE](https://arxiv.org/abs/2011.13456) 从连续时间描述加噪与反向过程，并给出相应的概率流 ODE。这说明扩散采样可以具有随机或确定性的不同形式。

## 潜空间扩散改变了什么

LDM 先用编码器把图像压缩成潜变量，再在潜空间学习扩散，最后通过解码器输出像素图像。

改变的是生成建模的表示空间。文字条件、噪声预测与采样步骤仍需各自的机制。编码器的缩放、归一化和解码器版本必须对应，否则即使采样过程正常，图像也可能失真。

## 训练损失与图像质量

损失反映模型在指定时间分布和权重下的预测误差。图像质量还受表示损失、采样误差、条件遵循和数据覆盖影响。

低预测误差不直接等于文字正确、关系正确或主体一致。比较目标或模型时，应保持数据、评测协议与推理预算可比。

## 自检

<details>
<summary>训练用了许多时间步，推理时是否必须逐步照搬？</summary>

不必。模型学习不同时间或噪声水平的预测，推理可选择兼容的时间序列和求解器。减少步数会改变近似误差，不能任意跳步后仍期待相同质量。

</details>

## 参考资料

- [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) — 前向加噪与去噪训练。
- [Score-Based Generative Modeling through Stochastic Differential Equations](https://arxiv.org/abs/2011.13456) — 连续时间与概率流 ODE。
- [High-Resolution Image Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2112.10752) — 潜空间扩散。
- [Diffusers DDPMScheduler](https://huggingface.co/docs/diffusers/api/schedulers/ddpm) — 预测类型与调度器接口。
- [Progressive Distillation for Fast Sampling of Diffusion Models](https://arxiv.org/abs/2202.00512) — v 参数化与渐进蒸馏。

## 深度阅读｜[魔方AI空间](../../imgs/魔方AI空间.png)

- [深入浅出 Stable Diffusion 技术绘画原理](https://mp.weixin.qq.com/s/YsQvuhoGCJK5hNzSWVebIw)

---

[上一章：图像表示与生成范式](../02_图像表示与生成范式/README.md) · [下一章：流匹配与生成路径](../04_流匹配与生成路径/README.md) · [返回 AI 图像生成板块](../README.md)
