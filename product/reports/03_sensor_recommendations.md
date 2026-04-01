# Sensor Platform Recommendations

Evaluation of candidate sensor platforms for a custom PTSD biomarker wearable device. Our target form factor is **wrist + finger** — no chest patches or lab setups.

For reference on what our algorithms need, see [01_current_sensor_specs.md](01_current_sensor_specs.md) and [02_frequency_analysis.md](02_frequency_analysis.md).

---

## Executive Summary

| Platform | EDA | Cardiac | ACC | Temp | Form factor | Price | Best for |
|----------|-----|---------|-----|------|-------------|-------|----------|
| **PLUX biosignalsplux** | Finger, 16-bit, research-grade | PPG finger/ear, up to 1000 Hz | Yes | Add-on | Modular sensors + hub | ~€475+ (hub+EDA+PPG) | **Recommended: best EDA quality + finger placement** |
| **BITalino (r)evolution** | Same PLUX ecosystem, 10-bit | PPG sensor available | Yes | No (add-on) | Board + sensors | ~$220–280 | Budget prototyping, education |
| **Shimmer3R GSR+** | Finger, 12-bit, gel-compatible | PPG ear/finger, up to 512 Hz | Yes (IMU) | No (add-on) | Small body-worn unit | ~$500–700 | **Strong alternative: gel electrodes, SD logging** |
| **HealthyPi Move** | Wrist only (back electrodes) | PPG wrist+finger, ECG on-demand | Yes (IMU) | Yes | Smartwatch | ~$299 | Open-source dev platform, dual PPG |
| **Galaxy Watch 8** | Wrist, 1 Hz (too low) | PPG 25 Hz continuous | Yes | Yes | Consumer smartwatch | ~$340–400 | Long-wear HR/ACC studies (not EDA) |
| **Empatica E4** (current) | Wrist, 4 Hz, dry | PPG 64 Hz wrist | Yes | Yes | Wristband | ~$1,690 (discontinued) | Baseline reference |

**Top recommendation: PLUX biosignalsplux with finger EDA sensor**, optionally combined with HealthyPi Move for wrist context signals.

---

## 1. PLUX / biosignalsplux — Primary Recommendation

### Why PLUX

PLUX EDA is the strongest candidate because it solves our #1 problem: **finger-placed EDA with research-grade signal quality**. This directly addresses the palmar vs wrist placement gap (AUC 0.685 vs 0.507) identified in our analysis.

### 1.1 PLUX EDA Sensor (biosignalsplux)

| Parameter | Value | Comparison to our needs |
|-----------|-------|------------------------|
| **Sampling rate** | Up to 1000 Hz (hub-controlled) | Far exceeds our 4 Hz minimum |
| **Resolution** | 16-bit (from hub ADC) | Matches Biopac |
| **Bandwidth** | 0–3 Hz | Covers tonic + phasic SCR content. Slightly narrower than Biopac's DC–10 Hz but our L1 decomposition only uses content below ~2 Hz |
| **Placement** | **Finger (palmar surface)** | Same placement as Biopac — ~100× more sweat glands than wrist |
| **Electrode type** | Ag/AgCl with gel compatible | Can use same electrode type as Biopac |
| **Form factor** | Miniature sensor board + lead wires | Small enough for ambulatory use |
| **Price** | ~€175 (sensor only) | |

**Key advantage:** Finger placement with gel electrodes should achieve SNR comparable to Biopac, potentially allowing us to use λ_s ≈ 0.1–0.3 instead of 1.0–5.0. This could recover the Biopac-level EDA predictive performance (AUC 0.685) in an ambulatory setting.

**Bandwidth note:** The 0–3 Hz bandwidth is adequate for our decomposition (Bateman IRF τ₁=0.7s, SCR content peaks around 0.1–0.5 Hz). Biopac's wider 10 Hz bandwidth captures content we discard anyway (we downsample to 5 Hz).

### 1.2 PLUX PPG/BVP Sensor

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Sampling rate** | Up to 1000 Hz | Far exceeds our 64 Hz minimum |
| **Type** | Reflective green-light (~520 nm) | Same wavelength class as Empatica |
| **Placement** | Fingertip or earlobe | Finger = better contact than wrist |
| **Price** | ~€60 | |

**Finger PPG advantage:** Finger placement for PPG gives much better perfusion and contact than wrist, reducing the ~50% data loss problem we see with Empatica. Combined with the higher sampling rate, IBI timing precision would improve dramatically.

### 1.3 biosignalsplux Hub

| Parameter | Value |
|-----------|-------|
| **Channels** | Up to 8 simultaneous |
| **ADC** | 16-bit |
| **Max sampling** | Up to 3000 Hz per channel |
| **Connectivity** | Bluetooth (Classic) |
| **Battery** | ~12 hours |
| **Weight** | ~50 g |
| **Synchronization** | Hardware-synchronized across all channels |
| **SDK** | Python, MATLAB, C++, Android, Unity |
| **Price** | ~€300+ (hub only) |

**Synchronization** is critical for our EDA×TEMP coupling features — all channels sample from a single clock.

### 1.4 What PLUX doesn't have (out of the box)

- **No temperature sensor** in the standard kit — available as add-on (~€50–100)
- **No accelerometer** in the standard hub — BITalino board includes ACC; biosignalsplux ACC sensor available separately
- **Not a wrist-worn device** — it's a modular research system with a body-worn hub + wired sensors
- **Requires PLUX hub** — sensors are not standalone components

### 1.5 PLUX pricing estimate

| Item | Price |
|------|-------|
| biosignalsplux hub (8-ch, BT) | ~€300 |
| EDA sensor | ~€175 |
| PPG/BVP sensor | ~€60 |
| ACC sensor | ~€50 |
| Temperature sensor (if available) | ~€50–100 |
| **Total estimate** | **~€635–685** |

### 1.6 BITalino alternative (budget option)

| Parameter | BITalino | biosignalsplux |
|-----------|----------|---------------|
| ADC resolution | **10-bit** | **16-bit** |
| Max sampling | 1000 Hz | 3000 Hz |
| Channels | 6 | 8 |
| EDA quality | Good (same front-end) | Better (higher resolution) |
| Included sensors | EDA, ECG, EMG, ACC, LUX | Sensors sold separately |
| Price | **~$220** (full kit) | ~€635+ (hub + sensors) |
| Best for | Prototyping, budget | Production research |

**Recommendation:** Start with BITalino for pilot validation — use it to confirm that finger EDA produces better decomposition and higher AUC than wrist EDA in our pipeline. If results are positive, move to biosignalsplux for the main study.

---

## 2. Shimmer3R GSR+ — Strong Alternative

### Why Shimmer

Shimmer is the most established **ambulatory EDA research platform** with the specific advantage Uri asked about: **native gel electrode support** with Ag/AgCl snap connectors.

### 2.1 Specs

| Parameter | Value | Comparison to our needs |
|-----------|-------|------------------------|
| **EDA sampling** | 4–512 Hz (configurable) | Exceeds our 4 Hz minimum |
| **EDA resolution** | 12-bit | Lower than Biopac (16-bit) but adequate |
| **EDA range** | ~0.1–500 µS | Covers full physiological range |
| **EDA method** | Constant voltage (~0.5V DC) | Same as Biopac |
| **PPG sampling** | 64–512 Hz | Matches or exceeds Empatica |
| **PPG placement** | Earlobe (default), finger adapter available | Earlobe = good perfusion |
| **IMU** | 6-DOF (accel + gyro) + magnetometer | More than we need |
| **Battery** | ~6–8h (streaming), ~14–24h (SD logging) | Adequate for CAPS session, marginal for sleep |
| **Storage** | microSD card (onboard) | Enables offline recording |
| **Connectivity** | Bluetooth 2.1+ EDR | Good range (~10m) |
| **Weight** | ~23–30 g | Comparable to Empatica |
| **Price** | ~$500–700 | |

### 2.2 Gel electrode details (Uri's question)

| Aspect | Detail |
|--------|--------|
| **Connector type** | Standard 4mm snap/stud (same as ECG electrodes) |
| **Compatible electrodes** | Any Ag/AgCl snap electrode — Biopac EL507, Kendall, Ambu, etc. |
| **Recommended gel** | **Isotonic gel** (0.05M NaCl) per SPR guidelines — not standard ECG gel |
| **Placement** | Palmar surface of digits 2-3 (index + middle finger) or thenar/hypothenar |
| **Attachment** | Adhesive ring on electrode + snap to Shimmer lead wire |
| **Cost per electrode** | ~$0.20–1.00 (disposable) |

**Key advantage:** The snap connector means you can use the exact same Ag/AgCl gel electrodes as Biopac (EL507). This gives the closest possible signal quality to our lab reference in an ambulatory form factor.

### 2.3 Shimmer vs PLUX comparison

| Factor | Shimmer3R GSR+ | PLUX biosignalsplux |
|--------|---------------|---------------------|
| **EDA resolution** | 12-bit | **16-bit** |
| **Gel electrode support** | **Native snap connectors** | Compatible with adapters |
| **PPG** | Earlobe/finger, up to 512 Hz | Finger, up to 1000 Hz |
| **Onboard storage** | **Yes (microSD)** | No (streaming only) |
| **Temperature** | No (add-on) | No (add-on) |
| **SDK** | Python, MATLAB, Android, LabVIEW | Python, MATLAB, C++, Android |
| **Software** | ConsensysPRO (bundled) | OpenSignals (bundled) |
| **Validation** | Multiple published studies | Some published studies |
| **Price** | ~$500–700 | ~€635+ |
| **Multi-device sync** | Yes (ConsensysPRO) | Yes (OpenSignals) |

**Shimmer wins on:** Gel electrode support, onboard storage, validation literature, self-contained form factor.
**PLUX wins on:** ADC resolution, sampling rate flexibility, multi-sensor synchronization.

### 2.4 Limitation

- **No skin temperature sensor** in the base unit — this is a gap for our CAPS Context features (TEMP_mean, TEMP_slope, EDA_TEMP_coupling)
- Would need an external temperature probe or a second device for temperature

---

## 3. HealthyPi Move — Open-Source Smartwatch

### Why consider it

Fully open-source (hardware + firmware + app), watch form factor, and includes **dual PPG** (wrist + finger probe). Dor's suggestion.

### 3.1 Specs

| Parameter | Value | Comparison to our needs |
|-----------|-------|------------------------|
| **EDA** | Wrist electrodes (back of watch) | Same limitation as Empatica — wrist placement |
| **PPG (wrist)** | MAX86141, green/red/IR, ~128 Hz | Better than Galaxy Watch (25 Hz) |
| **PPG (finger)** | MAX30101 finger probe included | **Unique advantage** — finger PPG for better IBI |
| **ECG** | MAX30001, single-lead, 125 Hz | On-demand (touch bezel), not continuous |
| **Temperature** | MAX30208 contact sensor | On skin, research-grade chip |
| **IMU** | BMI323, 6-DOF | Standard |
| **Battery** | 300 mAh, up to 5 days | Good |
| **Connectivity** | BLE 6.0 | Modern, low power |
| **Storage** | 128 MB flash (~10 days) | Good for overnight |
| **Open source** | **Fully open HW + FW + App** | Can modify everything |
| **MCU** | nRF5340 (Zephyr RTOS) | Customizable firmware |
| **Price** | ~$299 | Good value |
| **Availability** | Shipping ~May 2026 | Not yet available |

### 3.2 Strengths

1. **Finger PPG probe included** — could give better IBI than wrist-only PPG
2. **Fully open source** — can modify firmware for custom sampling rates, data formats
3. **Temperature sensor** on-board — covers our CAPS Context needs
4. **ECG capable** — even if on-demand, could validate against PPG IBI
5. **Affordable** — $299 for a complete multi-sensor watch

### 3.3 Limitations

1. **EDA is wrist-only** — same fundamental SNR problem as Empatica (AUC 0.507). Cannot do finger EDA.
2. **Not yet shipping** — estimated May 2026, crowdfunded product
3. **No validation studies** — unproven signal quality
4. **ECG is on-demand** — not continuous, user must touch bezel
5. **EDA specs not detailed** — no published sampling rate, resolution, or bandwidth for the EDA sensor

### 3.4 Potential role

Best as a **complementary context device** (wrist ACC, temperature, wrist PPG) alongside a dedicated finger EDA sensor (PLUX or Shimmer). The open firmware could be modified to optimize for our specific data collection needs.

---

## 4. Samsung Galaxy Watch 8 — Consumer Smartwatch

### Why Dor suggested it

Mass-market, polished, long battery, multi-wavelength PPG, and Samsung Health Sensor SDK enables raw data access.

### 4.1 Key specs for our use case

| Signal | Rate | Our minimum | Verdict |
|--------|------|-------------|---------|
| **EDA** | **1 Hz** | 4 Hz | **Below minimum — not usable** |
| **PPG** | 25 Hz continuous / 100 Hz on-demand | 64 Hz | **Below minimum for continuous IBI** |
| **ECG** | 500 Hz | 250 Hz | Good but **on-demand only (30s touch)** |
| **ACC** | 25 Hz | 4 Hz | Adequate |
| **Temperature** | 1 Hz | 1 Hz | Adequate |

### 4.2 Strengths

- Multi-wavelength PPG (green + IR + red) — better than single-channel
- 5 ATM water resistance — robust for multi-day wear
- Battery: ~3.5 days with ACC+HR research app (CLAID framework)
- Consumer-grade comfort and design — patients more likely to wear it
- $340–400 — affordable

### 4.3 Limitations

1. **EDA at 1 Hz is below our 4 Hz minimum** — cannot do L1 tonic/phasic decomposition
2. **PPG at 25 Hz** gives ~40 ms IBI jitter — worse than Empatica's 64 Hz (~16 ms)
3. **Wrist EDA placement** — same fundamental problem (AUC 0.507)
4. **SDK rates are fixed** — cannot increase EDA or PPG sampling
5. **Samsung Partner Program** required — gated access
6. **ECG on-demand only** — cannot passively monitor during CAPS interview
7. **EDA only available on Watch 8+** — not backward compatible

### 4.4 Potential role

Could serve as an **ACC + temperature context device** (those signals are adequate), but **not for EDA or primary cardiac monitoring** in our pipeline. The comfort factor and battery life are real advantages for multi-day wear studies, but the signal specs don't meet our requirements for the core biomarker signals.

---

## 5. Comparison Matrix

### 5.1 Signal quality vs our requirements

| Requirement | Our min | Empatica E4 | PLUX | Shimmer | HealthyPi | Galaxy Watch 8 |
|------------|---------|-------------|------|---------|-----------|---------------|
| **EDA rate** | 4 Hz | 4 Hz ✓ | Up to 1000 Hz ✓✓ | Up to 512 Hz ✓✓ | Unknown | 1 Hz ✗ |
| **EDA placement** | Palmar preferred | Wrist ✗ | **Finger ✓✓** | **Finger ✓✓** | Wrist ✗ | Wrist ✗ |
| **EDA resolution** | ≥12 bit | ~10-12 bit | **16-bit ✓✓** | 12-bit ✓ | Unknown | Unknown |
| **Gel electrodes** | Preferred | No | Compatible | **Native snap ✓✓** | No | No |
| **PPG rate** | ≥64 Hz | 64 Hz ✓ | Up to 1000 Hz ✓✓ | Up to 512 Hz ✓✓ | ~128 Hz ✓ | 25 Hz ✗ |
| **PPG placement** | Finger preferred | Wrist | **Finger ✓✓** | Ear/finger ✓ | Wrist + **finger ✓** | Wrist |
| **ACC rate** | ≥4 Hz | 32 Hz ✓ | Yes ✓ | Yes ✓ | Yes ✓ | 25 Hz ✓ |
| **Temperature** | ≥1 Hz | 4 Hz ✓ | Add-on | Add-on | **Yes ✓** | 1 Hz ✓ |
| **Synchronization** | Required | Yes | **Yes (hw clock) ✓✓** | Yes ✓ | Yes ✓ | Partial |

### 5.2 Practical considerations

| Factor | Empatica E4 | PLUX | Shimmer | HealthyPi | Galaxy Watch 8 |
|--------|-------------|------|---------|-----------|---------------|
| **Patient comfort** | Good (wristband) | Moderate (hub + wires) | Moderate (body-worn + wires) | Good (watch) | **Excellent (consumer watch)** |
| **Battery life** | 20-24h | ~12h | 6-24h | Up to 5 days | ~3.5 days |
| **Onboard storage** | ~60h | No (stream only) | **Yes (microSD)** | 128 MB (~10 days) | Yes |
| **Open source** | No | Partial (SDK) | No (SDK) | **Fully open** | No |
| **Validation** | **Many studies** | Some studies | **Multiple studies** | None | Some (consumer) |
| **Price** | ~$1,690 (discontinued) | ~€635+ | ~$500-700 | ~$299 | ~$340-400 |
| **Availability** | Discontinued (EmbracePlus successor) | Available | Available | ~May 2026 | Available |
| **Multi-day sleep** | Yes | Marginal (12h) | Marginal (6-24h) | Yes | **Yes** |

---

## 6. Recommended Configurations

### Option A: Best Signal Quality (Recommended)

**PLUX biosignalsplux** with finger EDA + finger PPG

- Finger EDA → palmar-grade signal quality → expected AUC recovery toward 0.685
- Finger PPG → better IBI precision than wrist, less data loss
- Hardware-synchronized signals → enables EDA×TEMP coupling
- Add temperature sensor for context features

**Gaps to fill:** Need wrist ACC for sleep/context (add PLUX ACC sensor or pair with a consumer watch/band for overnight ACC). Hub battery (12h) is marginal for overnight sleep studies.

**Cost:** ~€635–685 per subject
**Risk:** Moderate — wired sensors may reduce patient compliance vs wristband

### Option B: Best Gel Electrode Support

**Shimmer3R GSR+** with gel Ag/AgCl finger electrodes

- Native snap connectors → use same Biopac EL507 electrodes
- Isotonic gel → closest match to lab-grade impedance
- SD card → reliable overnight logging
- Well-validated in published research

**Gaps to fill:** No temperature sensor — need external probe or second device. PPG default is earlobe (finger adapter available but less standard).

**Cost:** ~$500–700 per subject
**Risk:** Low — proven platform, but gel electrodes add setup complexity

### Option C: Budget / Pilot Validation

**BITalino (r)evolution** kit for initial testing

- Test whether finger EDA (even at 10-bit) outperforms Empatica wrist EDA in our L1 pipeline
- Quick validation before investing in biosignalsplux or Shimmer
- All-in-one board with EDA, PPG, ACC

**Cost:** ~$220
**Risk:** Low cost, low commitment — but 10-bit resolution may not show the full improvement

### Option D: Dual-Device (Finger + Wrist)

**PLUX EDA (finger)** + **HealthyPi Move or Galaxy Watch 8 (wrist)**

- PLUX finger EDA for the primary biomarker signal
- Watch for ACC, temperature, and wrist PPG (context features)
- Two devices but covers all modalities

**Gaps:** Time synchronization between devices (BLE timestamp alignment). HealthyPi not yet shipping. Galaxy Watch EDA unusable but ACC/TEMP are fine.

**Cost:** ~€475 (PLUX hub+EDA+PPG) + $299–400 (watch)

### Option E: Maximum Integration (Future)

**Custom device** using components from the reference table (Sensor_Reference_Table.docx):

- **AFE4900** (TI) for PPG — 1 kHz, 24-bit, finger placement
- **ADPD4100** (ADI) for multimodal — PPG + EDA + temp on one chip
- **BMI160/323** for ACC
- **TMP117** for skin temperature
- **XIAO ESP32-S3** as MCU
- Finger ring or clip form factor

**Cost:** ~$50–100 in components (plus PCB, enclosure, firmware development)
**Risk:** High engineering effort, but maximum control over specs and placement

---

## 7. Recommendation Summary

**For immediate next step:**

1. **Buy a BITalino kit (~$220)** and run a quick pilot: collect finger EDA from 5–10 subjects during a CAPS-like session, process through our L1 pipeline, and compare AUC to Empatica wrist EDA. This validates the core hypothesis (finger placement recovers signal) before committing to a more expensive platform.

2. **If pilot confirms finger EDA advantage:** Invest in **PLUX biosignalsplux** or **Shimmer3R GSR+** for the main study. Choice depends on whether gel electrodes (Shimmer) or higher resolution + multi-sensor sync (PLUX) is more important.

3. **For context signals (ACC, temperature):** Pair with a **consumer watch** (Galaxy Watch 8 or similar) for comfortable multi-day wear. These signals need low sampling rates and work fine from the wrist.

4. **Monitor HealthyPi Move** — if it ships with good signal quality, the open-source + finger PPG combination could be very useful as a complementary device.

**What to avoid:**
- Don't rely on Galaxy Watch 8 for EDA (1 Hz, wrist = doubly inadequate)
- Don't invest in expensive platforms before validating the finger EDA hypothesis
- Don't try to build custom hardware before establishing the target specs through pilot data

---

*Sources: Sensor_Reference_Table.docx (project reference), PLUX/BITalino specs (plux.info), Shimmer specs (shimmersensing.com), Samsung Health Sensor SDK documentation, HealthyPi Move (protocentral.com/Crowd Supply), project analysis (see [01_current_sensor_specs.md](01_current_sensor_specs.md))*
