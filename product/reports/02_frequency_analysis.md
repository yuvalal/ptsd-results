# Frequency & Sampling Analysis: What Our Algorithms Actually Use

This document traces each signal from raw acquisition through to feature extraction, identifying exactly what frequency content matters and where downsampling occurs. The goal is to determine the minimum sampling requirements for a custom sensor.

---

## 1. EDA Signal Processing

### 1.1 Signal chain

```
Raw acquisition → Trim flat edges → [Downsample] → Normalize → L1 Decomposition → Feature extraction
```

### 1.2 Biopac EDA (2000 Hz → 5 Hz)

| Stage | Rate | Operation | What happens |
|-------|------|-----------|-------------|
| Acquisition | 2000 Hz | Biopac EDA100C | Hardware bandwidth: DC–10 Hz |
| **Decimation** | **→ 5 Hz** | `scipy.signal.decimate()` | Zero-phase anti-alias filter + 400× downsampling |
| Trimming | 5 Hz | Remove flat edges | Grace period 30s, threshold 0.01 µS |
| Normalization | 5 Hz | Scale median → 1.5 µS | Makes solver params portable |
| L1 solve | 5 Hz | cvxpy/SCS | Tonic/phasic/driver separation |
| Features | — | Aggregate | 8 features per task period |

**Critical finding:** We throw away 99.75% of the samples (2000→5 Hz) before doing anything useful. The anti-aliasing filter in `decimate()` removes everything above 2.5 Hz (Nyquist at 5 Hz). The Biopac's hardware LP filter at 10 Hz already eliminates high-frequency content.

**What frequency content matters:**
- **Tonic drift:** <0.01 Hz (very slow baseline changes over minutes)
- **Phasic SCR waveform:** 0.05–0.5 Hz (rise time ~1-3 s, recovery ~3-10 s)
- **SCR onset resolution:** Limited by Bateman IRF with τ₁=0.7 s — the impulse response itself has a ~0.7 s rise, so timing precision finer than ~0.5 s adds nothing

### 1.3 Empatica EDA (4 Hz native)

| Stage | Rate | Operation | What happens |
|-------|------|-----------|-------------|
| Acquisition | 4 Hz | Empatica E4 wrist sensor | Native rate |
| Trimming | 4 Hz | Remove flat edges | Same as Biopac |
| Normalization | 4 Hz | Scale median → 1.5 µS | Same |
| L1 solve | 4 Hz | cvxpy/SCS | Same model, λ_s=1.0 (vs 0.1 for Biopac) |
| Features | — | Aggregate | 11 features per session |

**No downsampling at all.** The 4 Hz native rate is used directly. Nyquist = 2 Hz, which captures the full SCR waveform.

### 1.4 Sleep EDA (4 Hz, 30-min windows)

Additional preprocessing for noisy overnight recordings:
- 5-sample trimmed mean filter (smoothing at ~1.25 s window)
- λ_s increased to 5.0 (very sparse, fewer false SCR detections)
- NeuroKit2 alternative: same 4 Hz input, internal IIR filtering

### 1.5 EDA Frequency Verdict

| Content | Frequency range | Captured at 4 Hz? | Captured at 2 Hz? |
|---------|----------------|-------------------|-------------------|
| Tonic baseline | <0.01 Hz | Yes | Yes |
| SCR onset | 0.05–0.5 Hz | Yes | Yes |
| SCR waveform | 0.05–1.0 Hz | Yes | Yes |
| Fast sympathetic burst | ~1 Hz | Marginal (Nyquist) | No |

**Minimum EDA sampling rate: 4 Hz** (proven in production). 8 Hz would add margin. Anything above 10 Hz provides zero benefit for our decomposition.

---

## 2. Cardiac / HRV Signal Processing

### 2.1 Signal chain

```
Raw BVP/ECG → Bandpass filter → Peak detection → IBI series → [Resample to 2 Hz] → LP filter → log() → L1 Decomposition → Features
```

### 2.2 From BVP to IBI (Empatica, 64 Hz)

| Stage | Rate | Operation | Details |
|-------|------|-----------|---------|
| Acquisition | 64 Hz | Empatica E4 green PPG | Wrist-worn, reflectance |
| **Bandpass** | 64 Hz | **0.5–8 Hz** Butterworth 3rd order | Isolates cardiac fundamental + harmonics |
| Inversion | 64 Hz | Signal × (-1) | E4 convention: systolic = negative |
| Peak detection | 64 Hz | `scipy.signal.find_peaks()` | Adaptive threshold (20% of range), min distance 0.3 s |
| IBI extraction | Irregular (~1-2 Hz) | Time between peaks | Artifact filter: remove <0.3 s or >2.0 s |

**Bandpass filter analysis (0.5–8 Hz):**
- **0.5 Hz high-pass:** Removes baseline wander / motion drift
- **8 Hz low-pass:** Removes high-frequency noise. At 64 Hz sampling, the Nyquist is 32 Hz — so we discard everything above 8 Hz anyway
- **Heart rate range covered:** 0.5 Hz = 30 bpm, 8 Hz = 480 bpm. Physiological range is ~40-200 bpm (0.67–3.33 Hz)
- **Harmonics:** The 2nd and 3rd harmonics of the PPG pulse (important for peak shape) extend to ~6-10 Hz at high heart rates. The 8 Hz cutoff preserves these for typical heart rates.

**IBI timing precision at 64 Hz:**
- Inter-sample interval = 15.625 ms
- This means IBI values are quantized to ~16 ms steps
- For a typical IBI of 800 ms, this is ~2% timing jitter
- This jitter appears as high-frequency noise in the IBI series

### 2.3 From ECG to IBI (Biopac, 2000 Hz)

| Stage | Rate | Operation | Details |
|-------|------|-----------|---------|
| Acquisition | 2000 Hz | Biopac ECG100C | Chest electrodes |
| R-peak detection | 2000 Hz | Various algorithms | Sub-millisecond timing |
| IBI extraction | Irregular (~1-2 Hz) | Time between R-peaks | Very precise timing |

**IBI timing precision at 2000 Hz:**
- Inter-sample interval = 0.5 ms
- For 800 ms IBI, this is 0.06% jitter — essentially negligible
- No additional filtering needed for quantization

### 2.4 IBI to HRV Decomposition (both devices, 2 Hz)

| Stage | Rate | Operation | Details |
|-------|------|-----------|---------|
| **Resampling** | **→ 2 Hz** | Linear interpolation of log(IBI) | Regular grid for matrix solver |
| **LP filter** | 2 Hz | **0.5 Hz cutoff**, Butterworth 3rd order | Removes quantization jitter from 64 Hz PPG |
| Log transform | 2 Hz | log(IBI) | Converts multiplicative ANS effects to additive |
| L1 solve | 2 Hz | cvxpy/SCS | Baseline + sympathetic + parasympathetic |
| Features | — | Aggregate | 14 features per session |

**Why 2 Hz decomposition rate?**
- Parasympathetic time constant τ_p = 0.5 s → characteristic frequency ~0.32 Hz
- Nyquist at 2 Hz = 1.0 Hz → captures parasympathetic dynamics with margin
- Sympathetic time constant τ_s = 10.0 s → characteristic frequency ~0.016 Hz → easily captured

**Why LP filter at 0.5 Hz?**
- At 64 Hz PPG sampling, IBI quantization jitter creates noise at ~0.5-1.0 Hz
- The LP filter at 0.5 Hz removes this while preserving all physiological content:
  - Parasympathetic (RSA): 0.15–0.4 Hz → **preserved**
  - Sympathetic (Mayer waves): 0.04–0.15 Hz → **preserved**
  - Baseline drift: <0.04 Hz → **preserved**
- If PPG sampling were higher (e.g., 128+ Hz), quantization jitter would be smaller and this filter could potentially be relaxed

### 2.5 Spectral Content of HRV

Standard HRV frequency bands (for reference):

| Band | Range | ANS component | Captured at 2 Hz? |
|------|-------|---------------|-------------------|
| VLF | 0.003–0.04 Hz | Thermoregulation, hormonal | Yes |
| **LF** | **0.04–0.15 Hz** | **Mixed sympathetic/parasympathetic** | **Yes** |
| **HF** | **0.15–0.4 Hz** | **Parasympathetic (respiratory sinus arrhythmia)** | **Yes** |
| >HF | >0.4 Hz | Not physiologically meaningful | No (filtered out) |

Our L1 decomposition doesn't use frequency bands directly — it uses time-domain exponential convolution. But the time constants map to these bands:
- τ_s = 10.0 s → f = 1/(2π×10) = 0.016 Hz (VLF/LF boundary)
- τ_p = 0.5 s → f = 1/(2π×0.5) = 0.318 Hz (HF band)

### 2.6 Personalized tau estimation (spectral method)

For advanced parameter tuning, we estimate subject-specific time constants:
- Resample IBI to **4 Hz** grid
- Welch PSD with ~60-second windows
- Find peak frequencies in LF (0.04–0.15 Hz) and HF (0.15–0.4 Hz) bands
- Convert: τ = 1/(2πf_peak)
- Constraints: τ_p ∈ [0.2, 2.0] s, τ_s ∈ [3.0, 30.0] s

This requires the IBI series to have sufficient frequency resolution up to 0.4 Hz → minimum 1 Hz IBI rate (Nyquist). Our 2 Hz decomposition rate provides this.

### 2.7 Cardiac Frequency Verdict

**For IBI extraction (peak detection):**

| PPG sampling rate | IBI precision | Jitter at 800ms IBI | Post-LP-filter quality |
|-------------------|--------------|---------------------|----------------------|
| 32 Hz | 31.25 ms | 3.9% | Poor — may distort RSA |
| **64 Hz** | **15.6 ms** | **2.0%** | **Adequate with 0.5 Hz LP** |
| 128 Hz | 7.8 ms | 1.0% | Good — less filtering needed |
| 256 Hz | 3.9 ms | 0.5% | Very good |
| 2000 Hz (Biopac) | 0.5 ms | 0.06% | Excellent |

**Minimum PPG rate: 64 Hz** (proven, but marginal). 128 Hz recommended for improved IBI precision and less aggressive post-filtering.

**For ECG (if used instead of PPG):** 250 Hz is standard for R-peak detection (4 ms precision).

---

## 3. Accelerometer Processing

### 3.1 Signal chain

```
Raw 3-axis ACC (32 Hz) → magnitude → subtract gravity → downsample to 1 Hz → threshold → sleep/wake + context features
```

| Stage | Rate | Operation |
|-------|------|-----------|
| Acquisition | 32 Hz | 3-axis accelerometer |
| Magnitude | 32 Hz | √(x² + y² + z²) |
| Movement | 32 Hz | |magnitude - 1g| |
| **Downsample** | **→ 1 Hz** | Block average over 32 samples |
| Classification | 1 Hz | Threshold at 0.05 g |
| Features | — | Sleep metrics (bout analysis) + CAPS context (session statistics) |

**Two uses:**
1. **Sleep quality** (overnight): Threshold-based bout analysis → 6 features (standalone AUC 0.619)
2. **CAPS Context** (interview): Session-level motion statistics → 4 features (ACC_motion_mean/std/max/pct_active). Captures patient restlessness/agitation.
3. **Artifact gating**: Identifies clean windows for sleep EDA/HRV processing.

**Frequency content:** We care about presence/absence of movement over seconds-to-minutes timescales. No spectral analysis is performed on ACC data.

**Minimum ACC sampling rate: 4 Hz** would be sufficient for all current use cases. Even 1 Hz (direct acquisition) would likely work if the sensor has adequate noise filtering.

---

## 4. Temperature Processing

### 4.1 Signal chain

```
Raw TEMP (4 Hz) → session-level statistics → context features
```

Used in the **CAPS Context** feature set (`empatica_caps_context_temp_acc_v1`):
- **5 features**: TEMP_mean, TEMP_std, TEMP_range, TEMP_slope, TEMP_initial
- **2 cross-modal features**: EDA_TEMP_coupling, EDA_TEMP_coupling_abs (Pearson correlation between EDA and temperature during the session)

**Frequency content:** Skin temperature reflects peripheral vasoconstriction/vasodilation driven by sympathetic activation. Changes occur over minutes — the slowest signal we measure.
- Thermoregulatory cycles: 0.001–0.01 Hz (minutes to tens of minutes)
- Stress-induced vasoconstriction: onset ~30-60 s, recovery ~5-10 min

**Minimum temperature sampling rate: 1 Hz** is vastly sufficient. Even 0.1 Hz (one sample per 10 seconds) captures all relevant dynamics. The current 4 Hz is more than adequate.

**Significance:** The CAPS Context feature set (TEMP + ACC combined, 11 features) achieves standalone AUC 0.647–0.675 and adds meaningful value in combinations — caps_context + caps_hr → AUC 0.814. The EDA_TEMP_coupling features are particularly interesting as they capture sympathetic coherence across modalities.

---

## 5. Do Higher Frequencies Contribute Anything?

### 5.1 Before downsampling — is information lost?

**EDA (2000 → 5 Hz):**
- The Biopac hardware bandwidth is DC–10 Hz. The biological EDA signal contains no meaningful content above ~2 Hz.
- The `decimate()` function applies a zero-phase anti-aliasing filter before downsampling, so no aliasing occurs.
- **Verdict: No useful information is lost.** The 2000 Hz captures zero additional EDA content compared to 5 Hz.

**BVP/PPG (64 Hz → 2 Hz IBI):**
- The 64 Hz signal is bandpass filtered to 0.5–8 Hz for peak detection.
- Higher harmonics of the pulse waveform (>8 Hz) could theoretically improve peak localization, but we don't use them.
- The main benefit of higher PPG rate is **IBI timing precision** (reduced quantization). At 64 Hz, we compensate with LP filtering at 0.5 Hz.
- **Verdict: Higher PPG rate (128+ Hz) would improve IBI precision and reduce the need for aggressive LP filtering, potentially preserving more HF parasympathetic content near 0.4 Hz.** This is the one area where more samples could help.

**ECG (2000 Hz for R-peak):**
- At 2000 Hz, R-peak timing is precise to 0.5 ms. R-peaks have ~40 ms width, so 250 Hz (4 ms) captures them adequately.
- Frequencies above ~150 Hz in ECG are mostly electrode/cable noise, not cardiac signal.
- **Verdict: 250 Hz is sufficient for ECG R-peak detection. Going higher adds negligible benefit.**

**ACC (32 Hz → 1 Hz):**
- We compute block averages. No high-frequency motion content is used.
- **Verdict: No information loss that matters.**

### 5.2 Could pre-downsample processing extract more?

One question is whether the raw high-frequency signal contains patterns we're currently ignoring:

| Signal | Higher-freq content | Could it help? | Practical? |
|--------|-------------------|----------------|-----------|
| EDA 2000 Hz | Electrode noise, 50/60 Hz interference | No | No — it's noise |
| PPG 64 Hz | Pulse waveform morphology (dicrotic notch, pulse transit time) | **Possibly** — pulse shape features correlate with vascular stiffness and sympathetic tone | Would require new feature extraction pipeline |
| ECG 2000 Hz | QRS morphology, T-wave, P-wave | **Possibly** — QT interval, T-wave alternans are stress markers | Would require clinical-grade ECG analysis |
| ACC 32 Hz | Fine motor tremor (8-12 Hz) | **Possibly** — tremor is an anxiety marker | Would require spectral analysis of ACC |

These are future research directions, not current needs. Our existing pipeline discards this information by design.

---

## 6. Summary: Minimum Sampling Requirements

Based on what our algorithms actually use:

| Signal | Current rate | Downsampled to | Minimum needed | Recommended | Rationale |
|--------|-------------|----------------|----------------|-------------|-----------|
| **EDA** | 4–2000 Hz | 4–5 Hz | **4 Hz** | **8 Hz** | Nyquist for SCR content (~1 Hz max). 8 Hz adds margin. |
| **PPG/BVP** | 64 Hz | 2 Hz (IBI grid) | **64 Hz** | **128 Hz** | Better IBI precision reduces quantization noise. Less LP filtering needed, preserving HF HRV. |
| **ECG** | 2000 Hz | 2 Hz (IBI grid) | **250 Hz** | **500 Hz** | Standard for R-peak detection. 500 Hz matches research convention. |
| **ACC** | 32 Hz | 1 Hz | **4 Hz** | **16 Hz** | Motion detection only. 16 Hz allows future tremor analysis. |
| **Temperature** | 4 Hz | — | **0.1 Hz** | **1 Hz** | Very slow signal. 1 Hz is convention. |

### Critical insight: SNR matters more than sampling rate

Our decomposition algorithms use the same mathematical model (L1 convex optimization) for both Biopac and Empatica data. The only parameter that changes is **sparsity (λ_s)**: 0.1 for high-SNR Biopac vs 1.0–5.0 for low-SNR Empatica. This directly tells us that **signal quality (noise, electrode contact, placement) is the dominant factor**, not sampling rate.

A custom device should invest its complexity budget in:
1. **Better electrode contact** (gel or semi-dry electrodes vs fully dry)
2. **Better placement options** (palmar EDA, chest ECG)
3. **Motion artifact rejection** (hardware filtering or multi-sensor fusion)

…rather than raw ADC speed.

---

*Sources: [decomposition_methods.md](../../reference/decomposition_methods.md), [feature_sets.md](../../reference/feature_sets.md), project codebase (l1_eda_solver.py, l1_hrv_solver.py, batch_eda.py, batch_hrv.py, empatica_config.py)*
