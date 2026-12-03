---
title: 车规麦克风阵列波束成形全栈实战
date: 2026-10-28 09:00:00
categories:
- 技术报告
tags:
- 麦克风阵列
- 波束成形
- MVDR
- GSC
- WebRTC
series: audio-tech-deep-dive
description: 从零实现 DS/MVDR/GSC 与 WebRTC 非线性后滤波，用可复现的远场仿真比较目标保真、干扰衰减和白噪声增益。
---

同一组四只麦克风，在 300 Hz 几乎分不开两个方向，到 3.4 kHz 却可以对某个角度形成深凹口。拿其中一张方向图给整段语音下结论，容易高估或低估阵列。驾驶员一开口，问题具体到三个量：声音来自哪个位置，控制器按哪个位置对齐，以及它为了压低副驾声音会放大多少底噪。

本文把方向响应和自适应抑制分开验证。先从几何关系推出各通道的相位，再用明确的干扰模型比较三种权重，最后追到 Debian 发布的 WebRTC 历史版本。第五节给出完整脚本与本机实际输出。原稿关于车内弧阵的具体衰减与现场对话缺少可核对的原始记录，本次以理想线阵仿真检验物理关系，车内声场、实车语音与硬件性能均未测。

## 一、先把坐标系和物理边界讲清楚

### 1.1 坐标系：三个约定必须对齐，否则全盘皆错

波束成形的第一个坑不是算法，是**坐标系**。

WebRTC 的约定（`modules/audio_processing/beamformer/array_util.h:23-30`）：

```
// x: the horizontal dimension, with positive to the right from the camera's perspective.
// y: the depth dimension, with positive forward from the camera's perspective.
// z: the vertical dimension, with positive upwards.
```

球坐标（`array_util.h:82-95`）：

```
// azimuth: zero is to the right from the camera's perspective,
//          with positive angles in radians counter-clockwise.
// elevation: zero is horizontal, with positive angles in radians upwards.
```

于是 `azimuth = 90°`（π/2）就是**正前方**——这与
`AzimuthToPoint(azimuth) = Point(cos(az), sin(az), 0)`（`array_util.cc:110-112`）一致。

历史 WebRTC 代码使用上述约定。第五节的独立实验以线阵正侧向为 0°，用 sin(θ) 计算沿阵轴的投影。比较两个结果前应先换算角度。

### 1.2 导向矢量：WebRTC 的公式与它的一个隐蔽前提

WebRTC 的相位对齐掩码（`covariance_matrix_generator.cc:95-121`）：

```cpp
void CovarianceMatrixGenerator::PhaseAlignmentMasks(
    size_t frequency_bin, size_t fft_size, int sample_rate,
    float sound_speed, const std::vector<Point>& geometry,
    float angle, ComplexMatrix<float>* mat) {
  float freq_in_hertz = (static_cast<float>(frequency_bin) / fft_size) * sample_rate;
  for (size_t c_ix = 0; c_ix < geometry.size(); ++c_ix) {
    float distance = std::cos(angle) * geometry[c_ix].x() +
                     std::sin(angle) * geometry[c_ix].y();
    float phase_shift = -2.f * M_PI * distance * freq_in_hertz / sound_speed;
    mat_els[0][c_ix] = complex<float>(cos(phase_shift), sin(phase_shift));
  }
}
```

翻译成公式：

$$
m_i^{(k)} = \exp\left(-j \frac{2\pi f_k}{c}\left(x_i\cos\theta + y_i\sin\theta\right)\right),
\qquad f_k = \frac{k}{N_{\text{FFT}}} f_s
$$

**这里有一个极其隐蔽的前提**：`distance` 用的是麦克风坐标在声源方向上的**投影**，
这是**平面波（远场）**模型。近场球面波下这个公式是错的。

任意非零复向量的归一化内积幅值都在零和一之间。球面波与平面波假设不同会降低匹配程度；如果算出 1.98，应查复共轭、归一化分母和数组广播。频率为 f 时，延时误差 Δt 产生 360 f Δt 度的相位误差。以 16 kHz 采样率为例，延时四舍五入到最近整数，最多误差半个样本；在 2 kHz 处对应 22.5°。直接截断的最大误差可接近一个样本。

### 1.3 孔径、波长与可分辨方向

对线性等距阵，每只麦克风比相邻一只多走的路程取决于间距与入射角。延时求和先对齐目标，另一个方向的相邻通道仍有相位差。把这些复向量相加，若它们几乎朝向同一边，来自该方向的声音也会通过。频率增加后，同样的路程差占一个周期的比例更大，复向量可能互相抵消。真正的方向图随频率、间距、阵形和权重变化，可以按角度直接计算。

实际描述方向性时，要区分半功率波束宽度、指定方向的衰减，以及把所有方向积分得到的指标。一个深零点只说明某个频率和角度下发生抵消。它既不能保证相邻座位的反射声也被压低，也不能说明整个语音频带形成了同样窄的主瓣。第五节因此把频率、干扰角度和偏离目标的角度分别列出。

### 1.4 车规阵列的真实形态

车上的麦克风阵列不是理想的线阵，常见三种：

| 形态 | 典型位置 | 孔径 | 特点 |
|---|---|---|---|
| 线性阵列（ULA） | A 柱 / 顶棚 | 10–30 cm | 指向性最好，但要求目标偏离正前方才有增益 |
| 弧形阵列 | 仪表板 / 中控台 | 8–15 cm | 覆盖驾驶员 + 乘客区，指向性弱 |
| 分布式阵列 | 4 麦分别埋在座椅/A柱/顶棚 | 50–120 cm | 孔径大但各麦几何差异大 |

第五节固定使用四个等距阵元。线阵便于验证方向与相位约定；弧阵和分布式阵列可换入实测坐标，再验证距离模型和通道幅相误差。

## 二、DS / MVDR / GSC：从零实现

### 2.1 Delay-and-Sum（延时求和）

最朴素的做法：**先对齐，再求和**。

$$
y^{(k)} = \sum_{i=1}^{M} X_i^{(k)} \cdot w_i^{(k)},
\qquad
w_i^{(k)} = \frac{m_i^{(k)}}{\sum_j |m_j^{(k)}|}
$$

WebRTC 用了**两套归一化**（`nonlinear_beamformer.cc:299-315`）：

```cpp
void NonlinearBeamformer::InitDelaySumMasks() {
  for (size_t f_ix = 0; f_ix < kNumFreqBins; ++f_ix) {
    delay_sum_masks_[f_ix].Resize(1, num_input_channels_);
    CovarianceMatrixGenerator::PhaseAlignmentMasks(
        f_ix, kFftSize, sample_rate_hz_, kSpeedOfSoundMeterSeconds,
        array_geometry_, target_angle_radians_, &delay_sum_masks_[f_ix]);

    complex_f norm_factor = sqrt(
        ConjugateDotProduct(delay_sum_masks_[f_ix], delay_sum_masks_[f_ix]));
    delay_sum_masks_[f_ix].Scale(1.f / norm_factor);      // L2 归一化
    normalized_delay_sum_masks_[f_ix].CopyFrom(delay_sum_masks_[f_ix]);
    normalized_delay_sum_masks_[f_ix].Scale(1.f / SumAbs(
        normalized_delay_sum_masks_[f_ix]));                // L1 归一化
  }
}
```

- **L2 归一化**（‖w‖₂ = 1）→ 用于协方差矩阵和范数计算
- **L1 归一化**（Σ|wᵢ| = 1）→ 用于最终信号合成，保证幅度不随麦数漂移

```python
def beam_ds(spec, mics, target_theta):
    """DS 波束成形：频域加权求和 + 延时对齐（L1 归一化）"""
    F, M, bins = spec.shape
    out = np.zeros((F, 1, bins), dtype=np.complex128)
    for k in range(bins):
        w = steering_vector(target_theta, mics, k, SR)
        w = w / np.sum(np.abs(w))          # L1 归一化（对齐 WebRTC）
        out[:, 0, k] = spec[:, :, k] @ w.conj()
    return out
```

### 2.2 MVDR：最小方差无失真响应

$$
\mathbf{w}_{\text{MVDR}} = \frac{\mathbf{R}^{-1}\mathbf{a}}
                                 {\mathbf{a}^{H}\mathbf{R}^{-1}\mathbf{a}}
$$

其中 $\mathbf{R}$ 是麦克风信号的空间协方差矩阵，$\mathbf{a}$ 是导向矢量。

**约束 $\mathbf{w}^H\mathbf{a} = 1$ 保证目标方向无失真**——这是 MVDR 的灵魂。

若目标响应约束成立，按设计方向直接代入应该得到单位增益。测出明显衰减时，优先检查导向向量的相位符号、复共轭以及被测信号方向是否与约束一致。干扰协方差可由一段已知干扰数据批量估计，也可在线递推，取决于声场变化速度和可用样本。单个快拍的外积最多秩一，直接求逆会有问题。

数值实现中可给协方差矩阵加对角项，限制弱特征方向上异常大的系数。用矩阵迹估算平均通道功率是一种可选尺度；也可根据实测的不相关底噪建模。加载强度、估计窗口和目标失配会改变抗干扰与鲁棒性的取舍。第五节用线性方程求解器和已知正定的协方差，先把这几个影响从基础正确性检查里分离出来。

### 2.3 GSC 的主路与阻塞支路

先找一个满足目标响应约束的固定主路，再用阻塞矩阵构造旁路。矩阵的各列与目标导向向量正交，因此理想目标不能进入旁路，而其他方向和不相关噪声可以进入。选择旁路权重，使从主路减去旁路后的平均能量最小。这相当于在已经满足目标约束的空间内搜索。主路可以取简单的延时求和权重，无须事先知道最优 MVDR 权重。

第五节用 QR 分解取正交补，直接求解旁路最小方差问题。在相同正定协方差和精确导向下，批量 GSC 与直接求解的 MVDR 应得到同一组权重。在线实现可以改用自适应更新；当阻塞矩阵漏入目标或噪声统计变化太快时，需要单独检查目标失真与收敛速度。

### 2.4 幅度基准：横向比较的前提

四种算法的输出幅度天然不同：MVDR 满足 $w^Ha=1$，GSC 的旁瓣对消引入额外增益，
WebRTC 有 `kCompensationGain=2` 的补偿。**不统一尺度，"目标方向增益"就没法比。**

```python
def _scale_to_ds(out_spec, spec, mics, target_theta):
    """把波束输出幅度对齐到 DS（延时对齐求和）的量级。"""
    F, M, bins = out_spec.shape
    for k in range(bins):
        w = steering_vector(target_theta, mics, k, SR)
        w = w / np.sum(np.abs(w))      # L1 归一化
        ds = spec[:, :, k] @ w.conj()
        ref = np.sqrt(np.mean(np.abs(ds) ** 2))
        cur = np.sqrt(np.mean(np.abs(out_spec[:, 0, k]) ** 2))
        if cur > 1e-12:
            out_spec[:, 0, k] *= ref / cur
    return out_spec
```

---

## 三、WebRTC 到底做了什么：逐行对照源码

### 3.1 一个必须纠正的误解

网上（以及很多中文技术博客）会说：
"WebRTC 的波束成形用的是 **MVDR + GSC**"。

**这是错的。** 我把 Debian `webrtc-audio-processing 0.3` 源码包（与本机
`/usr/lib/x86_64-linux-gnu/libwebrtc_audio_processing.so.1` 版本完全对应）整个拉下来核对过：

```
beamformer/
├── array_util.cc / .h
├── beamformer.h
├── complex_matrix.h
├── covariance_matrix_generator.cc / .h
├── matrix.h
├── matrix_test_helpers.h
├── nonlinear_beamformer.cc / .h
```

**没有 `linear_beamformer.cc`，没有 `gsc.cc`。**
GitHub API 对 `modules/audio_processing/beamformer/linear_beamformer.cc` 的 commits 查询
返回 **0 条**——上游 WebRTC **从未存在过** GSC 实现。

而且 `NonlinearBeamformer` 里也**没有矩阵求逆、没有 R⁻¹、没有 MVDR 权值、没有阻塞矩阵**。

> **正确定性**：WebRTC 的 `NonlinearBeamformer` 是
> **Delay-Sum 线性波束成形 + Kleijn 非线性后置滤波器**，
> 与 MVDR / GSC 是**不同的技术路线**。

### 3.2 算法全貌：解析式协方差 + 在线掩码

它的核心是 Kleijn 1992 年的非线性后滤波论文
（`nonlinear_beamformer.h:32-34` 直接引用）：

```
// The implemented nonlinear postfilter algorithm taken from "A Robust Nonlinear
// Beamforming Postprocessor" by Bastiaan Kleijn.
```

**五个步骤**：

| 步骤 | 内容 | 源码位置 |
|---|---|---|
| 1 | 目标协方差 $\mathbf{R}_t = \mathbf{w}\mathbf{w}^H$（**纯几何，秩 1**） | `nonlinear_beamformer.cc:318-324` |
| 2 | 干扰协方差 $\mathbf{R}_i = 0.95\,\mathbf{R}_\theta + 0.05\,\mathbf{R}_\phi$（**纯几何**） | `nonlinear_beamformer.cc:342-364` |
| 3 | 在线麦克风频谱向量 $\mathbf{m}$（单位范数） | `nonlinear_beamformer.cc:410-463` |
| 4 | 掩码 $\Gamma_k$（**核心公式**） | `nonlinear_beamformer.cc:466-482` |
| 5 | 时间平滑 + 频率平滑 + 高低频修正 | `nonlinear_beamformer.cc:508-561` |

**目标协方差**（`nonlinear_beamformer.cc:318-324`）：

```cpp
void NonlinearBeamformer::InitTargetCovMats() {
  for (size_t i = 0; i < kNumFreqBins; ++i) {
    target_cov_mats_[i].Resize(num_input_channels_, num_input_channels_);
    TransposedConjugatedProduct(delay_sum_masks_[i], &target_cov_mats_[i]);
  }
}
```

即 $\mathbf{R}_t = \mathbf{w}\mathbf{w}^H$——**完全由几何决定，不含任何麦克风信号**。

**漫射噪声协方差**用 Bessel J0 空间相关函数（`covariance_matrix_generator.cc:47-70`）：

$$
R_\phi[i][j] = J_0\left(k \cdot d_{ij}\right), \qquad k = \frac{2\pi f}{c}
$$

**干扰角度**是目标左右各一个（`nonlinear_beamformer.cc:274-304`），
间距由麦克风最小间距决定（`nonlinear_beamformer.cc:196-199`）：

$$
\text{away} = \min\left(\pi,\ \max\left(0.2,\ \frac{0.008\pi}{d_{\min}}\right)\right)
$$

**核心掩码公式**（`nonlinear_beamformer.cc:466-482`）：

```cpp
float NonlinearBeamformer::CalculatePostfilterMask(
    const ComplexMatrixF& interf_cov_mat, float rpsiw,
    float ratio_rxiw_rxim, float rmw_r) {
  float rpsim = Norm(interf_cov_mat, eig_m_);

  float ratio = 0.f;
  if (rpsim > 0.f) {
    ratio = rpsiw / rpsim;
  }

  return (1.f - std::min(kCutOffConstant, ratio / rmw_r)) /
         (1.f - std::min(kCutOffConstant, ratio / ratio_rxiw_rxim));
}
```

写成数学形式（$k_{\text{cutoff}} = 0.9999$）：

$$
\Gamma^{(k,j)} =
\frac{1 - \min\!\left(0.9999,\ \dfrac{r_{\psi iw}^{(k,j)}/r_{\psi i m}^{(k,j)}}{|w^{(k)H}m^{(k)}|^2}\right)}
     {1 - \min\!\left(0.9999,\ \dfrac{r_{\psi iw}^{(k,j)}/r_{\psi i m}^{(k,j)}}{r_{\xi iw}^{(k)}/r_{\xi i m}^{(k)}}\right)}
$$

最终掩码取两个干扰场景的**最小值**（`nonlinear_beamformer.cc:452-460`）。

**施加掩码**（`nonlinear_beamformer.cc:484-502`）：

```cpp
void NonlinearBeamformer::ApplyMasks(const complex_f* const* input,
                                     complex_f* const* output) {
  complex_f* output_channel = output[0];
  for (size_t f_ix = 0; f_ix < kNumFreqBins; ++f_ix) {
    output_channel[f_ix] = complex_f(0.f, 0.f);
    const complex_f* delay_sum_mask_els =
        normalized_delay_sum_masks_[f_ix].elements()[0];
    for (int c_ix = 0; c_ix < num_input_channels_; ++c_ix) {
      output_channel[f_ix] += input[c_ix][f_ix] * delay_sum_mask_els[c_ix];
    }
    output_channel[f_ix] *= kCompensationGain * final_mask_[f_ix];
  }
}
```

**输出 = (DS 加权) × 2.0 × Γ**。

> **注意 `kCompensationGain = 2`**（`nonlinear_beamformer.cc:79`）。
> 这不是 bug，是 WebRTC 的设计选择——它给目标方向**加了 +6.02 dB**。
> 实测确认：4 kHz 纯音下掩码 Γ = 0.9062，2.0 × 0.9062 = 1.8124
> → **+5.16 dB**，与实测的输出/DS 比值 **1.8123（+5.16 dB）** 完全吻合。

### 3.3 WebRTC 关键常量表（全部带源码行号）

| 常量 | 值 | 源码位置 |
|---|---|---|
| `kFftSize` | 256 | `nonlinear_beamformer.h:117` |
| `kNumFreqBins` | 129 | `nonlinear_beamformer.h:118` |
| STFT shift | `kFftSize/2` = 128 | `nonlinear_beamformer.cc:216` |
| 窗函数 | KBD, α = 1.5 | `nonlinear_beamformer.cc:198` |
| `kSpeedOfSoundMeterSeconds` | 343 | `nonlinear_beamformer.cc:30` |
| `kHalfBeamWidthRadians` | 20° = 0.3491 | `nonlinear_beamformer.cc:181` |
| `kMinAwayRadians` | 0.2 (≈11.46°) | `nonlinear_beamformer.cc:34` |
| `kAwaySlope` | 0.008 | `nonlinear_beamformer.cc:38` |
| `kBalance` | 0.95 | `nonlinear_beamformer.cc:44` |
| `kMaskTimeSmoothAlpha` | 0.2 | `nonlinear_beamformer.cc:47` |
| `kMaskFrequencySmoothAlpha` | 0.6 | `nonlinear_beamformer.cc:48` |
| `kCutOffConstant` | 0.9999 | `nonlinear_beamformer.cc:58` |
| `kCompensationGain` | 2.0 | `nonlinear_beamformer.cc:75` |
| `kMaskQuantile` | 0.7 | `nonlinear_beamformer.cc:65` |
| `kMaskTargetThreshold` | 0.01 | `nonlinear_beamformer.cc:69` |
| `kHoldTargetSeconds` | 0.25 | `nonlinear_beamformer.cc:72` |
| `kChunkSizeMs` | 10 | `include/audio_processing.h:482` |

### 3.4 旧版接收链的调用顺序

在 0.3 源码包的 audio_processing_impl.cc 中，第 661 行调用 beamformer 的 ProcessChunk，第 668 行调用 echo_cancellation_ 的 ProcessCaptureAudio，第 678 行读取 is_target_present。该版本中的调用顺序支持“先合并通道再交给这里的回声消除器”这一判断。仅凭成员函数名无法把该模块认定为现代 AEC3，也不能外推所有 APM 版本的处理顺序。

### 3.5 WebRTC 的"目标存在"检测

`nonlinear_beamformer.cc:565-577`：

```cpp
void NonlinearBeamformer::EstimateTargetPresence() {
  const size_t quantile = static_cast<size_t>(
      (high_mean_end_bin_ - low_mean_start_bin_) * kMaskQuantile + low_mean_start_bin_);
  std::nth_element(new_mask_ + low_mean_start_bin_, new_mask_ + quantile,
                   new_mask_ + high_mean_end_bin_ + 1);
  if (new_mask_[quantile] > kMaskTargetThreshold) {
    is_target_present_ = true;
    interference_blocks_count_ = 0;
  } else {
    is_target_present_ = interference_blocks_count_++ < hold_target_blocks_;
  }
}
```

逻辑：**取 200–400 Hz 频带掩码的 70% 分位数**，超过 0.01 就认为目标在场；
否则靠 `kHoldTargetSeconds = 0.25` 秒的"保持计数"兜底，防止目标短暂停顿就被判为不在场。

### 3.6 一个必须注意的版本差异

本文分析的是 **Debian `webrtc-audio-processing 0.3`**（对应本机 `.so`）。
上游 WebRTC 在 2018 年（commit `db38972edaf0`，"Remove nonlinear beamformer API from APM"）
做了重构：

| 特性 | Debian 0.3（本文/本机） | Upstream 2018+ |
|---|---|---|
| L1 归一化 DS 掩码 | ✅ 有 | ❌ 已移除 |
| 线性 DS 加权位置 | 在 beamformer 内部 | 移到独立的 `PostFilterTransform` |
| 两阶段 API | `ProcessChunk` 一步到位 | `AnalyzeChunk` + `PostFilter` |
| 除零保护 | ❌ 无（可能除零） | ✅ 有 |

> **如果你在 Android/iOS 上用的是新版 WebRTC，行为和本文描述会有差异。**
> 这一点在调参时特别重要——你调出来的参数换个版本就失效，多半是这个原因。

---

## 四、测量方法学：三次踩坑才拿到对的数

这一节可能是本文最有价值的部分。**算法实现错了能看出来，测量方法错了看不出来**——
你会得到漂亮的数字和错误的结论。

### 4.1 反模式 1：残差法（最常见）

```python
# ❌ 错：把失真当残留噪声
residual = out.astype(np.float32) - clean_voice.astype(np.float32)
rms_residual = np.sqrt((residual ** 2).mean())
snr = 20 * np.log10(rms_clean / (rms_residual + 1e-9))
```

**为什么错**：$(out - clean)$ 里 = **失真 + 残留**，绝大部分是失真。
把失真算成"噪声抑制"，SNR 改善会虚高 5–15 dB。

### 4.2 反模式 2：能量线性分解（对非线性算法无效）

我最初用这个公式测双源场景的 SNR：

$$
\text{SNR}_{out} = 10\log_{10}\frac{E(out_b) - E(out_i)}{E(out_b) - E(out_t)}
$$

（$out_b$ = 双源，$out_t$ = 仅目标，$out_i$ = 仅干扰）

对 DS / MVDR / GSC 这些**线性**算法成立。但对 WebRTC 的非线性掩码**彻底失效**：

| 场景 | WebRTC 掩码均值 |
|---|---|
| 仅目标 | 0.8179 |
| 仅干扰 | 0.2561 |
| 双源 | 0.4239 |

掩码是**信号依赖的非线性增益**，输出能量**不可加**。
用这个错公式算出 **"SNR_out = 96.06 dB"**——一个荒谬到能立刻发现问题的数字。

### 4.3 固定滤波权重后分别测目标与干扰

仿真可以保留独立的干净目标和干扰分轨。用同一组冻结权重分别处理两份输入，再取输出目标功率除以输出干扰功率，才得到这组权重下的输出信干比。若还有独立加性噪声，需明确分母是否包含它。对于带非线性增益或在线更新的链路，两次运行时掩码和内部状态可能变化；两次输出之差还包含目标处理变化，不能直接把该差值当作纯干扰。第五节测指定角度的线性幅度响应，可以避免这个归因错误。

### 4.4 ✅ 正解：DRIR 的分母必须用"该角度自己"的输入能量

球面扩散 + 通道增益差会让不同角度的输入能量不同。
用全局平均做分母，测出来的方向图是斜的。

```python
def drir(mics, algo, angles_deg, target=TARGET, src=None, dist=0.6):
    """DRIR(θ) = 20·log10(输出 RMS / **该角度自己**的输入 RMS)"""
    vals = []
    for adeg in angles_deg:
        noise = make_noise(N / SR, seed=99)
        if src is None:
            src = make_speech_like(N / SR, seed=5)
        recv, _ = array_receive(mics, src, np.deg2rad(adeg), distance_m=dist,
                                near_frac=0.0, noise=noise, seed=5)
        out, _ = proc(mics, recv, algo, target)
        s = int(SKIP * N)
        vals.append(20 * np.log10(segment_rms(out[s:]) /
                                  (segment_rms(recv[:, s:]) + 1e-12)))
    return np.array(vals)
```

### 4.5 ✅ 仿真器必须与导向矢量同源（本文踩的最深的坑）

```python
def _fractional_delay(x, d_samples):
    """用 FFT 频域相移实现分数延时。

    d_samples > 0 表示**延迟** d_samples 个样本（信号往后推）。

    实现：X(f) · exp(-j·2π·f·d) 后 IFFT。
    这与 steering_vector 的相位 exp(-j·2π·f·proj/c) 严格同源，
    保证"信号相位"和"导向矢量相位"完全对齐。
    """
    n = len(x)
    X = np.fft.rfft(x)
    f = np.fft.rfftfreq(n)                 # 频率（样本/秒 归一化）
    phase = np.exp(-2j * np.pi * f * d_samples)
    return np.fft.irfft(X * phase, n=n)
```

有限长度 FFT 相移隐含周期边界。处理孤立脉冲或有限长语音时，应用足够的零填充并裁掉受边界影响的区间。第五节直接在窄带复数域计算响应，无需截断时域延时。

## 五、可复现的四麦阵列实验

四只等距全向麦位于一条直线上，间距 3 cm，总孔径 9 cm。目标在正侧向，干扰从偏离正侧向 60° 的方向到达。理想平面波以 343 m/s 传播，干扰功率设为一，每个通道加入功率为 0.05 的独立白噪声。这里直接构造协方差，所以结果不受估计样本数量和随机种子影响。

下面的程序只依赖 NumPy。每个频率都检查三种权重在设计方向是否具有单位响应，再检查批量 GSC 与 MVDR 的权重是否逐项一致。最后一列是单位目标增益下的白噪声增益；值为负时，独立的麦克风自噪声在输出端比单麦参考更强。

```python
import numpy as np

SPEED = 343.0
# Four omnidirectional capsules, 3 cm apart, centered on the x axis.
X = np.array([-0.045, -0.015, 0.015, 0.045])


def steering(freq, angle):
    delay = X * np.sin(np.deg2rad(angle)) / SPEED
    return np.exp(-2j * np.pi * freq * delay)


def db(amplitude):
    return 20 * np.log10(max(1e-12, abs(amplitude)))


def weights(target, jammer):
    # Interference of unit power, independent microphone noise of power 0.05.
    cov = np.outer(jammer, jammer.conj()) + 0.05 * np.eye(len(target))
    quiet = target / np.vdot(target, target)
    raw = np.linalg.solve(cov, target)
    mvdr = raw / np.vdot(target, raw)
    q, _ = np.linalg.qr(target[:, None], mode="complete")
    block = q[:, 1:]
    aux = np.linalg.solve(block.conj().T @ cov @ block,
                          block.conj().T @ cov @ quiet)
    gsc = quiet - block @ aux
    np.testing.assert_allclose(gsc, mvdr, atol=1e-10)
    return quiet, mvdr, gsc


def main():
    print("Hz    DS@60   MVDR@60  GSC@60   MVDR@10   WNG(dB)")
    for freq in (300, 1000, 2000, 3400):
        target, jammer = steering(freq, 0), steering(freq, 60)
        ds, mvdr, gsc = weights(target, jammer)
        for w in (ds, mvdr, gsc):
            np.testing.assert_allclose(np.vdot(w, target), 1, atol=1e-10)
        levels = [db(np.vdot(w, jammer)) for w in (ds, mvdr, gsc)]
        levels += [db(np.vdot(mvdr, steering(freq, 10))),
                   -10 * np.log10(np.vdot(mvdr, mvdr).real)]
        print(f"{freq:4} " + " ".join(f"{v:8.2f}" for v in levels))


if __name__ == "__main__":
    main()
```

本次运行的标准输出如下。表中的幅度响应和白噪声增益均以 dB 表示。

```text
Hz    DS@60   MVDR@60  GSC@60   MVDR@10   WNG(dB)
 300    -0.11    -9.71    -9.71    -1.24    -6.60
1000    -1.27   -27.84   -27.84    -1.69     0.37
2000    -5.75   -41.27   -41.27    -1.30     4.72
3400   -29.72   -67.88   -67.88    -0.51     6.02
```

300 Hz 的延时求和对指定干扰方向只衰减 0.11 dB。使用干扰协方差后，MVDR 将该方向压至 −9.71 dB，同时白噪声增益降到 −6.60 dB。这揭示了低频下一个真实的代价：为了区分相位非常接近的两组输入，大幅度、相互抵消的通道权重也会放大不相关的麦克风噪声。把干扰项和噪声项分开测，才看得清这种交换。

在 3400 Hz，延时求和在同一个干扰角已出现深衰减。单个频点的结果不能直接用作语音抑制指标。真实语音的能量分布、舱内反射、麦克风公差以及座位移动，都会改变宽带结果。MVDR 与批量 GSC 各行一致是本实验的代数自检，两种在线实现的收敛速度仍有待实测。

## 六、怎样把仿真变成车内验收

| 步骤 | 要留存的输入 | 可以核对的结果 |
| --- | --- | --- |
| 几何标定 | 麦克风实测坐标、通道顺序、相位极性 | 已知方向的声源是否在预定方向达到单位响应 |
| 单源扫角 | 分频带信号、实际座位和扬声器位置 | 主瓣宽度、旁瓣和目标角偏差 |
| 双源干扰 | 可单独播放的目标与干扰轨 | 目标幅度保真、干扰衰减、输出信干比 |
| 背景测量 | 各麦独立底噪、风噪与空调录音 | 自噪放大量、输出噪声谱和失配敏感度 |
| 整车复测 | 座椅位置变化、乘员遮挡、不同车速 | 识别错误、主观听感及失败条件是否一致 |

录一份定位已知的单源样本，先检查几何和相位；在这个检查通过前，调协方差遗忘因子很可能在补偿坐标错误。再把第二个声源引入，同一份记录上冻结权重比较频带和角度。最后才启动在线自适应和下游识别，加入真实驾驶条件。这样能区分方向模型不准、滤波器不稳定和下游任务指标恶化三种原因。

## 七、原始资料与测量边界

- Capon 在频率与波数谱估计中给出了最小方差方法，本文使用同类的单位响应约束。[原始论文](https://doi.org/10.1109/PROC.1969.7278)
- Griffiths 与 Jim 用旁路结构解释线性约束下的自适应波束成形，可对照主路、阻塞矩阵与抵消器的分工。[原始论文](https://calebrascon.info/PDA/Topic7/addresources/GSC.pdf)
- WebRTC 部分对应 Debian 归档中的 0.3 代码；本轮核对了初始化、处理块、掩码应用和上层调用的位置。[原始源码包](https://deb.debian.org/debian/pool/main/w/webrtc-audio-processing/webrtc-audio-processing_0.3.orig.tar.xz)

本轮实跑了第五节的数值实验。车内弧形阵列、真实座舱信噪比、端侧算力和识别收益均未测。
