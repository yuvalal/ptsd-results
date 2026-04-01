# Current Sensor Specifications & Data Usage

This document catalogs the hardware specifications for the two physiological sensing platforms currently used in the project, along with how their data is used downstream. The goal is to establish baseline requirements for designing a comparable custom device.

---

## Executive Summary

Our custom device needs to capture five physiological signals. The table below summarizes what each signal contributes, what specs are needed, and what matters most.

| Signal | Role in PTSD prediction | Best standalone AUC | Min rate | Recommended rate | Critical design factor |
|--------|------------------------|--------------------:|----------|-----------------|----------------------|
| **EDA** | Sympathetic arousal (tonic/phasic decomposition) | 0.685 (palmar) / 0.507 (wrist) | 4 Hz | 8 Hz | **Placement** — palmar has ~100× more sweat glands than wrist. This is the #1 factor. |
| **Cardiac (PPG or ECG)** | Autonomic balance (sympathetic/parasympathetic HRV) | 0.766 (PPG/CAPS) / 0.711 (ECG/stress test)* | 64 Hz (PPG) / 250 Hz (ECG) | 128 Hz (PPG) / 500 Hz (ECG) | **Modality choice** — ECG eliminates ~50% PPG data loss, skin-tone bias, and IBI jitter. |
| **Temperature** | Peripheral vasoconstriction context; cross-modal coupling with EDA | 0.647–0.675 (as part of context set) | 1 Hz | 4 Hz | Low complexity — any skin-contact thermistor works. |
| **Accelerometer** | Motor restlessness; sleep quality; artifact gating for EDA/HRV | 0.619 (sleep quality) | 4 Hz | 16 Hz | Low complexity — standard MEMS sensor. |
| **EDA × TEMP coupling** | Sympathetic coherence across modalities | (included in context AUC) | — | — | Requires synchronized, co-located EDA and TEMP. |

### Key considerations for sensor selection

1. **SNR dominates over sampling rate.** We downsample every Biopac signal 100-400× before analysis. The Empatica's low rates are not the problem — its wrist placement and dry electrodes are. A custom device should invest in sensor contact and placement, not raw ADC speed.

2. **EDA placement is the single highest-impact decision.** Palmar EDA (AUC 0.685) vs wrist EDA (AUC 0.507, chance level) — same algorithm, same math, 100× difference in sweat gland density. A finger ring, palm patch, or fingertip clip could recover lab-grade EDA performance in a wearable form factor.

3. **ECG vs PPG is the second biggest decision.** ECG gives ~95% data completeness vs ~50% for PPG, eliminates skin-tone bias, and provides sub-millisecond IBI timing. Trade-off is comfort (chest patch vs wristband). *Note: the PPG AUC (0.766) exceeds ECG AUC (0.711) in our data, but this reflects the session type (CAPS trauma interview vs structured stress test), not sensor quality — ECG hardware is objectively superior for IBI extraction.*

4. **Context signals (temperature + accelerometer) are cheap and valuable.** Simple sensors, low sampling rates, but the CAPS Context feature set (11 features) achieves AUC 0.675 standalone and lifts caps_hr from 0.766 → 0.814 in combination.

5. **All signals should be synchronized** for cross-modal features (EDA_TEMP_coupling). A single device or tight time-sync protocol is needed.

---

## 1. Biopac MP160 (Lab-Grade Reference)

**Setting:** MRI scanner during structured stress test protocol (~30-60 min)
**Recording:** 4 simultaneous channels at 2000 Hz aggregate

### 1.1 EDA / GSR — Module EDA100C

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 2000 Hz (acquired) | System supports up to 200 kHz/channel |
| **ADC resolution** | 16-bit | From MP160 base unit |
| **Measurement range** | 0–100 µS | Two gain settings: 10 µS/V and 20 µS/V |
| **Excitation** | 0.5 V DC constant voltage | Non-polarizing technique |
| **Accuracy** | ±5% of reading | |
| **Noise floor** | < 0.01 µS RMS | |
| **Bandwidth** | DC to 10 Hz | Low-pass filtered at hardware level |
| **Input impedance** | >1 GΩ effective | Constant voltage method |
| **Electrode type** | Ag/AgCl disposable (EL507) | With isotonic NaCl gel |
| **Placement** | Medial phalanges, digits 2-3 | Non-dominant hand, palmar surface |
| **Electrode contact** | Wet (gel-coupled) | ~1 cm² contact area |

**How we use the data:**
- Downsampled from 2000 Hz → **5 Hz** via `scipy.signal.decimate()` (zero-phase polyphase decimation) before any analysis
- L1 convex decomposition into tonic baseline + phasic SCR components
- 64 features extracted (8 features × 8 task periods)
- **Implication:** The 2000 Hz acquisition is vastly oversampled for our needs. All useful EDA content is below 2 Hz.

### 1.2 ECG — Module ECG100C

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 2000 Hz (acquired) | |
| **ADC resolution** | 16-bit | |
| **Gain settings** | 500, 1000, 2000, 5000 | Selectable |
| **Measurement range** | ±10 mV (at gain=1000) | |
| **Bandwidth** | 0.05–150 Hz | Switchable HP: 0.05/0.5 Hz; LP: 35/150 Hz |
| **CMRR** | >110 dB at 50/60 Hz | |
| **Input impedance** | 2–200 MΩ | Configuration dependent |
| **Noise** | < 0.1 µV RMS | Referred to input, 0.05–35 Hz bandwidth |
| **Accuracy** | ±5% of reading | |
| **Electrode type** | Disposable Ag/AgCl snap (EL503/504) | |
| **Placement** | Modified Lead II (RA, LL, RL ground) | Standard 3-lead research config |

**How we use the data:**
- R-peak detection at native 2000 Hz → inter-beat interval (IBI) series
- IBI resampled to **2 Hz** regular grid (linear interpolation of log(IBI))
- Low-pass filtered at 0.5 Hz before decomposition
- L1 decomposition into baseline + sympathetic + parasympathetic components
- 48 features extracted (6 features × 8 task periods)
- **Implication:** We need enough temporal resolution for accurate R-peak detection. At 2000 Hz the timing precision is 0.5 ms. At 64 Hz (like Empatica) it's ~16 ms, which introduces quantization jitter that must be filtered.

### 1.3 PPG — Module PPG100C

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 2000 Hz (acquired) | |
| **ADC resolution** | 16-bit | |
| **Wavelength** | ~860 nm (infrared) | Reflectance or transmittance transducer |
| **Bandwidth** | DC to 50 Hz | |
| **Transducer** | TSD200/TSD200A | |
| **Placement** | Finger clip | |

**How we use the data:**
- Currently used as secondary HR source / validation
- Not the primary IBI source (ECG is preferred for Biopac sessions)

---

## 2. Empatica E4 (Wearable)

**Setting:** Worn during CAPS clinical interview (30-90 min) and overnight sleep recordings at home
**Form factor:** Wrist-worn bracelet, 25 g, 44×40×16 mm

### 2.1 EDA Sensor

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 4 Hz | |
| **Resolution** | ~0.001 µS per LSB | Approximately 10-12 bit effective |
| **Range** | 0.01–100 µS | |
| **Electrode material** | Silver (Ag) plated, dry | No gel required |
| **Electrode spacing** | ~25 mm | On ventral (inner) wrist |
| **Excitation** | 8 Hz AC, rectified | Constant voltage method |
| **Placement** | Ventral wrist | Integrated into bracelet |
| **Validated correlation** | r = 0.88–0.95 vs Biopac (SCL) | Published studies |

**How we use the data:**
- Used at native **4 Hz** — no downsampling
- Normalization: median scaled to 1.5 µS before decomposition
- Same L1 tonic/phasic decomposition as Biopac, but with higher sparsity (λ_s=1.0 vs 0.1) due to lower SNR
- 11 features extracted per session (CAPS) or per 30-min window (sleep)
- **Implication:** 4 Hz is sufficient for EDA decomposition. The limiting factor is SNR from dry wrist electrodes, not sampling rate.

### 2.2 BVP / PPG Sensor

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 64 Hz | |
| **LED type** | Green (~530 nm) | Reflectance mode, optimized for wrist |
| **Output** | Blood Volume Pulse waveform | Arbitrary units |
| **IBI output** | Event-based | From proprietary beat detection algorithm |
| **Signal polarity** | Inverted | Systolic peaks appear as negative deflections |

**How we use the data:**
- Bandpass filter: **0.5–8 Hz** (3rd-order Butterworth) to isolate cardiac signal
- Peak detection on inverted signal (adaptive threshold: 20% of signal range, min distance 0.3 s)
- IBI extraction → artifact filter (remove <0.3 s or >2.0 s intervals)
- Resample to **2 Hz** grid → low-pass at 0.5 Hz → log transform → L1 HRV decomposition
- 14 features per session
- **Implication:** 64 Hz gives ~16 ms IBI timing precision. This quantization jitter requires LP filtering at 0.5 Hz. Higher sampling rate would reduce this noise. The built-in IBI detection has only 3-31% coverage; we use our own peak detection instead.

**Known limitations:**
- ~50% data loss vs gold-standard Holter ECG (movement artifacts)
- Poor RMSSD/SDNN reliability at <5-minute windows
- Potential bias for darker skin tones (PPG technology limitation)
- Only useful for long-window (≥5 min) aggregate metrics

### 2.3 Accelerometer

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 32 Hz | |
| **Range** | ±2 g (default) | Configurable up to ±8 g |
| **Resolution** | 8-bit per axis | 0.015625 g/LSB at ±2g |
| **Axes** | 3 (X, Y, Z) | |
| **Output units** | 1/64 g | Must divide raw values by 64 |

**How we use the data:**
- Magnitude calculation: √(x² + y² + z²), movement extraction: |magnitude - 1g|, downsampled to **1 Hz** (32-sample block averaging)
- **Sleep quality features** (`empatica_sleep_quality`): 6 features from overnight ACC — pct_clean, pct_movement, longest_clean_min, n_movement_bouts, fragmentation_per_hour, duration_min. Standalone AUC 0.619.
- **CAPS Context features** (`empatica_caps_context_temp_acc_v1`): 4 features during CAPS interview — ACC_motion_mean, ACC_motion_std, ACC_motion_max, ACC_motion_pct_active. Captures patient restlessness/agitation during clinical assessment.
- **Artifact flagging**: Identifies clean vs movement windows for sleep EDA/HRV processing.
- **Implication:** ACC serves dual purpose — both as a direct predictor (motor restlessness correlates with PTSD) and as a quality gate for other signals. 32 Hz is more than sufficient; even 1 Hz post-processing rate works.

### 2.4 Temperature Sensor

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | 4 Hz | |
| **Type** | Infrared thermopile | Measures skin surface temperature |
| **Range** | -40 to 115 °C | Physiological range ~25-40 °C |
| **Resolution** | 0.02 °C | |
| **Accuracy** | ±0.2 °C | In physiological range |

**How we use the data:**
- Part of the **CAPS Context** feature set (`empatica_caps_context_temp_acc_v1`)
- 5 features extracted: TEMP_mean, TEMP_std, TEMP_range, TEMP_slope, TEMP_initial
- 2 cross-modal features: EDA_TEMP_coupling, EDA_TEMP_coupling_abs (correlation between EDA and temperature during session)
- Standalone AUC ~0.647–0.675; adds significant value in combos (caps_context + caps_hr → AUC 0.814)
- **Implication:** Temperature is a meaningful context signal. Skin temperature reflects peripheral vasoconstriction (sympathetic activation) and provides session-level context that complements EDA and HRV.

### 2.5 Overall Device

| Parameter | Value |
|-----------|-------|
| **Weight** | 25 g |
| **Battery life** | 20-24 h (streaming), 36+ h (recording) |
| **Water resistance** | IP22 (splash-resistant, not submersible) |
| **Connectivity** | Bluetooth 4.0 (BLE) + USB |
| **Internal memory** | ~60 hours of data |
| **Data format** | CSV per signal |

---

## 3. Side-by-Side Comparison

### 3.1 EDA Sensors

| Parameter | Biopac EDA100C | Empatica E4 | What matters for us |
|-----------|---------------|-------------|---------------------|
| Sampling rate | 2000 Hz | 4 Hz | **4 Hz is sufficient** (we downsample Biopac to 5 Hz) |
| Resolution | 16-bit | ~10-12 bit | Higher is better for small SCRs |
| Range | 0–100 µS | 0.01–100 µS | Both adequate |
| Noise floor | <0.01 µS | Not specified | Lab grade much cleaner |
| Electrodes | Ag/AgCl wet, palmar | Ag dry, wrist | Wet+palmar >> dry+wrist for SNR |
| Gel | Isotonic NaCl gel | None (dry) | Gel improves contact impedance |
| Bandwidth | DC–10 Hz | DC–2 Hz (Nyquist) | Sufficient for EDA |
| Placement | Fingers (palmar) | Wrist (ventral) | Palmar has ~100× more sweat glands |

### 3.2 Cardiac Sensors

| Parameter | Biopac ECG100C | Empatica E4 BVP | What matters for us |
|-----------|---------------|-----------------|---------------------|
| Modality | ECG (electrical) | PPG (optical) | ECG has much better R-peak timing |
| Sampling rate | 2000 Hz | 64 Hz | Higher = better IBI precision |
| IBI precision | 0.5 ms | ~16 ms | E4 jitter requires LP filtering |
| Data loss | Minimal (lab) | ~50% (ambulatory) | Major E4 limitation |
| Placement | Chest electrodes | Wrist LED | Chest ECG is gold standard |
| Skin tone sensitivity | None | Yes (PPG limitation) | Relevant for diverse cohorts |
| Short-window HRV | Reliable | Unreliable (<5 min) | Limits E4 feature resolution |

### 3.3 Accelerometer

| Parameter | Empatica E4 | What matters for us |
|-----------|-------------|---------------------|
| Sampling rate | 32 Hz | Used at 1 Hz — vastly oversampled |
| Resolution | 8-bit | Adequate for motion detection |
| Range | ±2 g | Sufficient for wrist movement |

---

## 4. Key Takeaways for Custom Sensor Design

### What we actually need (minimum viable specs):

| Signal | Min rate | Recommended | Min resolution | Placement | Contact type | Predictive value |
|--------|----------|-------------|----------------|-----------|--------------|-----------------|
| **EDA** | 4 Hz | 8 Hz | ≥12 bit | Palmar preferred, wrist acceptable | Dry OK, wet/semi-dry better | High (AUC 0.685 palmar) |
| **Cardiac (ECG or PPG)** | 64 Hz (PPG) / 250 Hz (ECG) | 128 Hz (PPG) / 500 Hz (ECG) | ≥12 bit | Chest (ECG) or wrist (PPG) | Depends on modality | High (AUC 0.766) |
| **Accelerometer** | 4 Hz | 16 Hz | ≥8 bit | Wrist or body | N/A | Medium (AUC 0.619 sleep; context features) |
| **Temperature** | 1 Hz | 4 Hz | ≥0.1 °C | Skin contact (wrist or near EDA) | Skin contact | Medium (part of context AUC 0.675; boosts HRV combos) |

### Where Biopac excels (and we can't easily replicate in a wearable):
1. **Palmar EDA placement** — 100× higher sweat gland density than wrist
2. **ECG vs PPG** — inherently better IBI timing precision
3. **Lab environment** — no motion artifacts
4. **Wet electrodes** — much better electrode-skin impedance

### Where Empatica is good enough:
1. **EDA at 4 Hz** — sufficient for tonic/phasic decomposition
2. **BVP at 64 Hz** — adequate for IBI extraction with LP filtering
3. **ACC at 32 Hz** — more than enough for motion classification
4. **Multi-night recording** — battery and storage for overnight sessions

### ECG option (if we choose electrical over optical cardiac sensing):

ECG is not currently used for waveform analysis — only as a high-precision beat detector for IBI. But it has significant advantages over PPG and could be included in a custom device.

| Parameter | Minimum for IBI | Recommended | Notes |
|-----------|----------------|-------------|-------|
| Sampling rate | 250 Hz | 500 Hz | Standard for R-peak detection |
| Resolution | ≥12 bit | 16 bit | For clean R-peak morphology |
| Bandwidth | 0.5–40 Hz | 0.05–150 Hz | Wider enables future waveform analysis |
| CMRR | >80 dB | >100 dB | For ambulatory use with motion |
| Leads | 1 (single-lead) | 2 (for redundancy) | Lead II equivalent sufficient |
| Electrode | Dry Ag/AgCl | Semi-dry hydrogel | Trade-off: comfort vs impedance |
| Placement | Chest strap/patch | Chest patch (disposable or reusable) | |

**ECG vs PPG trade-offs for a custom device:**

| Factor | ECG (chest) | PPG (wrist) | Winner |
|--------|-------------|-------------|--------|
| IBI precision | 0.5–4 ms | ~16 ms (at 64 Hz) | ECG |
| Data completeness | ~95%+ | ~50% (movement losses) | ECG |
| Skin tone bias | None | Yes (optical limitation) | ECG |
| Short-window HRV | Reliable | Unreliable <5 min | ECG |
| Comfort / wearability | Chest patch needed | Wrist-integrated | PPG |
| Multi-day wear | Skin irritation risk | Good | PPG |
| Additional signals | QRS morphology, QT interval | Pulse wave velocity | Both have extras |

If the custom device uses ECG, the 0.5 Hz LP filter on IBI could be relaxed or removed, preserving more HF parasympathetic content (0.15–0.4 Hz) that is currently attenuated.

---

## 5. SNR and Placement: The Real Bottleneck

This is the most important section for custom sensor design. Our data shows that **signal quality — not sampling rate — is the dominant factor** separating lab-grade from wearable performance.

### 5.1 Evidence from our own pipeline

The L1 decomposition uses the same mathematical model for both devices. The **only parameter that changes** is the sparsity penalty λ_s, which directly reflects how noisy the signal is:

| Configuration | λ_s | Interpretation | Standalone AUC |
|---------------|-----|----------------|----------------|
| **Biopac EDA** (lab, palmar, wet) | 0.1 | Low sparsity — signal is clean, allow many SCR detections | **0.685** |
| **Empatica CAPS EDA** (wrist, dry) | 1.0 | 10× more sparse — suppress false SCRs from noise | **0.507** (chance) |
| **Empatica Sleep EDA** (wrist, dry, overnight) | 5.0 | 50× more sparse — very noisy, minimal detections | **0.569** |

**The Empatica wrist EDA achieves chance-level prediction (AUC 0.507).** The same decomposition algorithm on Biopac palmar EDA achieves 0.685. This is not a sampling rate issue — Empatica EDA at 4 Hz has sufficient temporal resolution. The signal simply doesn't contain enough discriminative information because of where and how it's measured.

Meanwhile, **Empatica HRV achieves AUC 0.766** — better than Biopac EDA — because PPG-based heart rate, despite its limitations, is less sensitive to electrode placement than EDA.

### 5.2 Why placement matters so much for EDA

**Eccrine sweat gland density by body site:**

| Site | Glands per cm² | Relative to wrist |
|------|---------------|-------------------|
| **Palms (palmar surface)** | 370–700 | ~100× |
| **Fingertips** | 500+ | ~100× |
| **Forehead** | 175–360 | ~50× |
| **Forearm (dorsal)** | 100–150 | ~25× |
| **Ventral wrist** | 5–10 (eccrine only) | **1× (baseline)** |

EDA measures skin conductance changes driven by eccrine sweat gland activity (sympathetic nervous system). With ~100× fewer glands at the wrist, the signal amplitude is proportionally smaller, while electronic noise remains constant → drastically lower SNR.

This is confirmed by our normalization: Empatica EDA must be median-scaled to 1.5 µS before decomposition, while Biopac uses raw values — indicating very different baseline amplitudes.

### 5.3 Why electrode contact matters

**Electrode-skin impedance chain:**

| Factor | Biopac (wet, Ag/AgCl) | Empatica (dry, Ag) | Impact |
|--------|----------------------|--------------------|---------|
| **Electrode material** | Ag/AgCl (non-polarizable) | Ag (polarizable) | Ag/AgCl has lower half-cell potential drift |
| **Coupling medium** | Isotonic NaCl gel | Skin moisture (sweat) | Gel reduces impedance by 10-100× |
| **Contact area** | ~1 cm² (controlled) | ~2 cm² but variable | Wristband pressure varies with movement |
| **Contact stability** | Fixed (tape + gel) | Floating (bracelet) | Movement causes impedance fluctuations |
| **Impedance** | ~1–10 kΩ (stable) | ~50–500 kΩ (variable) | Higher impedance = more noise pickup |
| **Motion artifacts** | Minimal (fixed electrodes) | Significant (wrist movement) | Artifacts masquerade as SCRs |

**Key insight:** Dry wrist electrodes have ~50× higher and variable impedance compared to gel-coupled palmar electrodes. This impedance mismatch amplifies 50/60 Hz interference, motion artifacts, and thermal noise — all of which the L1 solver then has to suppress with higher λ_s.

### 5.4 PPG placement and skin tone

PPG (photoplethysmography) measures blood volume changes via light reflection. SNR depends on:

| Factor | Impact | Notes |
|--------|--------|-------|
| **Skin pigmentation** | Melanin absorbs green light (~530 nm) | Darker skin → weaker signal → more artifacts |
| **Subcutaneous fat** | Attenuates light penetration | Wrist varies more than finger |
| **Contact pressure** | Too little = poor coupling, too much = occludes vessels | Wristband tension is uncontrolled |
| **Ambient light** | Leaks into sensor | Wrist more exposed than finger clip |
| **Wavelength** | Green (530 nm) better for wrist than IR (860 nm) | E4 uses green; Biopac uses IR (finger) |
| **Movement** | Changes blood pooling + contact | Primary source of PPG data loss (~50%) |

**From our validation data:** The Empatica E4 lost ~50% of IBI data vs gold-standard Holter ECG. In 40-98% of 5-minute windows, more than 10% of beats were missing. This is primarily a motion artifact problem, not a sensor quality problem.

### 5.5 Implications for custom device design

**Priority ranking for investment (highest impact first):**

| Priority | Design choice | Why | Expected impact |
|----------|--------------|-----|-----------------|
| **1** | **EDA on palmar surface** (finger ring, palm patch, or fingertip clip) | ~100× more sweat glands → dramatically higher EDA amplitude | Could reduce λ_s from 1.0 to 0.1-0.3, recovering Biopac-level EDA performance |
| **2** | **ECG instead of (or alongside) PPG** | Eliminates skin-tone bias, ~50% data loss, and 16 ms IBI jitter | Reliable short-window HRV, no LP filtering needed |
| **3** | **Semi-dry or hydrogel electrodes** | 10-100× lower impedance than fully dry | Better EDA SNR without the inconvenience of wet gel |
| **4** | **Tight, stable skin contact** | Reduces motion-induced impedance fluctuations | Fewer false SCRs, less data loss |
| **5** | **Higher PPG rate (128 Hz)** — if keeping PPG | Reduces IBI quantization to ~8 ms | Less aggressive LP filtering, better HF HRV preservation |
| **6** | **Multi-wavelength PPG** (green + IR) | Reduces skin-tone sensitivity | Better equity across populations |

**What NOT to invest in:**
- EDA sampling above 8 Hz (zero benefit — we use 4-5 Hz)
- ECG sampling above 500 Hz (R-peak detection doesn't need it)
- ACC sampling above 16 Hz (we use 1 Hz)
- Extremely high ADC resolution (>16 bit) — impedance noise dominates anyway

---

*Sources: Biopac MP160 Hardware Guide, Empatica E4 Technical Specifications, project codebase (see [decomposition_methods.md](../../reference/decomposition_methods.md), [feature_sets.md](../../reference/feature_sets.md)), validation papers (see [docs/papers/](../../papers/)), sweat gland density from dermatology literature*
