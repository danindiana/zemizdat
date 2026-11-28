# 07 · Physical-layer (RF) fingerprinting of ZEMIZDAT nodes

**Status:** research note, 2026-11-28. Literature and chip documentation reviewed. **No ZB-1
measurements yet**: those are experiment E-RF.
**Threat:** A11 in [`threat_model.md`](threat_model.md). **Open question:** Q11 in
[`RESEARCH_QUESTIONS.md`](../09_final/RESEARCH_QUESTIONS.md).

## 1. Summary

* Anonymous extended advertising removes the **address** from a packet. It does not hide the
  **transmitter**.
* Every BLE packet a device sends carries small, stable imperfections of its own radio:
  * the frequency error of its crystal (carrier frequency offset, CFO, in ppm);
  * its modulation index;
  * on radios that share a Wi-Fi front end, I/Q offset and imbalance.
* A passive observer with a hobbyist SDR (software-defined radio, about $150) can measure these
  and link a device's packets across address rotation, salt rotation and changes of content.
* **Consequence for ZEMIZDAT:**
  * COURIER and EXCHANGE nodes are linkable over time by their radio hardware.
  * Only LISTEN, which never transmits, is immune.
  * The README, threat model, mitigations, failure matrix and executive verdict now say so.
* **Mitigation status:** randomising the carrier offset per event would be the main defence, but
  **neither v1 chip offers a documented way to do it** (§5). The remaining lead is the internal,
  register-selectable crystal load capacitors on Nordic's nRF5340 and nRF54L parts.

![RF fingerprint attack](../diagrams/13_rf_fingerprint_attack.png)

## 2. Mechanism

1. **Crystal error.** A BLE radio synthesises its 2.4 GHz carrier from a reference crystal (40 MHz
   on the ESP32-S3, 32 MHz on the nRF52840).
   * The crystal's error is fixed by its cut, its load capacitance and the board's stray
     capacitance.
   * The PLL multiplies that error up to the carrier: 10 ppm at 2.44 GHz ≈ 24 kHz.
   * The error is stable over a device's life. sdrtop reports a median drift of about 0.06 ppm.
   * It shifts with temperature: about 7 kHz for +10 °C in the S&P 2022 study.
2. **Modulation index.** The GFSK frequency deviation varies slightly from radio to radio.
3. **I/Q offset and imbalance.** These come from the transmit mixer.
   * They are significant on chips whose BLE shares a Wi-Fi-capable front end, such as the
     ESP32 family.
   * They are negligible on the BLE-only TI chips in the study.
   * They do not depend on temperature, so they complement CFO.
4. **Observer.** An SDR estimates these features from each received packet. Packets whose
   features stay within a small statistical distance are attributed to one transmitter, whatever
   their address or payload.

## 3. Evidence

### 3.1 Givehchian et al., IEEE S&P 2022 (UC San Diego)

* **Lab results (CFO alone):** 2.42 % false positives and 2.45 % false negatives.
* **Lab results (all features):** 1.21 % false positives. The lab set included 20 ESP32 boards.
* **Speed:** about 50 packets to build a fingerprint and about 10 to recognise a known device,
  i.e. roughly a minute with ordinary phone traffic. ZEMIZDAT's 2 events/s carousel supplies
  that in seconds.
* **Field study:** 647 addresses observed. 47.1 % were uniquely identifiable, and a further 15 %
  overlapped with exactly one other device.
* **Limits:** temperature blurs CFO, collisions between similar devices are common, and the
  authors conclude real-world tracking is "essentially a matter of luck".
* **Conclusion:** "fingerprinting bypasses MAC address randomization".
* **Countermeasures proposed:** a random, time-varying frequency offset in hardware (BLE tolerates
  about ±150 kHz), or randomised workload (costs battery). Firmware alone cannot fully fix it.

### 3.2 sdrtop `research/quartz` (open source)

* **Hardware and software:** HackRF One with a 2.4 GHz antenna, plus `monasd` ≥ 0.8.2. It
  estimates CFO (ppm) and modulation index per packet.
* **Matching rule:** 1-minute windows of ≥ 10 packets match when
  `hypot(Δppm/σppm, Δindex/σindex) ≤ 2`.
* **Sample recording:** 6 of 105 device pairs fell within 2 σ, about 6 % with a 95 % upper bound
  of 12 %. The other ~94 % of pairs were distinguishable.
* **Included tools:** fixture replay without a radio, `capture.py`, `anonymize.py` and
  `chance.py`.
* **Scope:** the tool states it is for research and education, and for observing one's own
  devices only.

## 4. Exposure by mode

![Exposure by mode](../diagrams/14_rf_exposure_by_mode.png)

| Linking channel | LISTEN | EXCHANGE | COURIER | Defeated by v1 defences? |
|---|---|---|---|---|
| Address (AdvA) | n/a (no TX) | no AdvA (anonymous adv) | no AdvA | **yes** |
| Beacon / salt | n/a | rotating salt, beacons off by default | same | **yes** (beacons off) |
| Content | n/a | its own pamphlets | everything carried | **no** (proved, [`impossibility_results.md`](../01_formal_model/impossibility_results.md)) |
| RF hardware (CFO, index, I/Q) | n/a | **linkable** | **linkable** | **no** |
| Presence (any RF at all) | none (to verify, E-L) | yes | yes | — |

The two remaining channels, content and RF hardware, are independent. An observer that combines
them does better than with either alone: the RF fingerprint narrows the candidate set, and the
carried library confirms the match.

![Linking over time](../diagrams/15_rf_linking_timeline.png)

## 5. Can a node randomise its carrier offset? (Q11(b), checked 2026-11-28)

![Mitigation options](../diagrams/16_rf_mitigation_options.png)

BLE permits a transmitter offset of about ±150 kHz (≈ ±62 ppm at 2.44 GHz). Randomising a few
ppm per event would stay inside that and blur CFO. Whether this is possible depends on whether
the controller lets software move the carrier in small steps.

| Chip | Documented frequency control | Per-event randomisation? |
|---|---|---|
| **ESP32-S3** (ZB-1) | **External** crystal load capacitors only, set at board design and checked with the Certification and Test Tool (target ±10 ppm, Hardware Design Guidelines). No crystal trim in the public `soc/esp32s3` register headers. No carrier-offset call in `esp_phy`. `SCK_DCAP` trims the slow RC clock, not the crystal. | **No documented means.** The ROM has undocumented PHY routines (`rom_write_chan_freq`, `rom_phy_en_hw_set_freq`), and newer Espressif PHY code has a `phy_freq_offset_set` symbol. Nothing documents their units or whether the BLE controller tolerates them. |
| ZB-1 board | The 40 MHz crystal sits **inside the ESP32-S3-MINI-1 module**. | A hardware trim (switched capacitors, a varactor) would need a bare-chip redesign. |
| **nRF52840** | HFXO has no trim register; Nordic tunes frequency with the external load capacitors (CLOCK chapter; DevZone). RADIO `FREQUENCY` is set in **1 MHz** steps (from known register layout; not re-fetched). | **No.** 1 MHz is more than 6 × the ±150 kHz tolerance, and the BLE controller owns the RADIO peripheral. |
| **nRF5340** | Internal HFXO load capacitors, `XOSC32MCAPS`. | **Open lead.** Step size, runtime change, controller tolerance unknown. |
| **nRF54L** series | Internal HFXO load capacitors, `XOSC32M.CONFIG.INTCAP`. | **Open lead**, same unknowns. |

**Other options and their costs:**

| Option | Effect | Cost / limit |
|---|---|---|
| LISTEN mode | no transmissions, nothing to fingerprint | cannot forward |
| Fewer, shorter COURIER sessions | fewer packets per observation window | slows spread; ~10 packets still identify a known device |
| Randomised workload / thermal state | blurs CFO via temperature | battery cost; I/Q features unaffected |
| Many identical boards from one crystal batch | more collisions in (ppm, index) space | uncertain; E-RF measures it |
| Internal-cap randomisation (nRF5340/nRF54L) | blurs CFO per event | unverified; must keep E1 reception ≥ 90 % |
| Bare-chip board with switchable crystal load | blurs CFO | new hardware revision; I/Q unchanged |

None of these touch the modulation index or I/Q imbalance (Q11(c)).

## 6. Measuring it on ZB-1: experiment E-RF

![E-RF experiment](../diagrams/17_erf_experiment.png)

The full procedure is in [`08_verification/test_plan.md`](../08_verification/test_plan.md#e-rf--radio-hardware-fingerprint-of-zb-1-boards--5-boards--hackrf-one).
In outline:
1. ≥ 5 ZB-1 boards, each running E1 mode M5 (anonymous, 2 events/s, 0 dBm), recorded one at a
   time.
2. All boards at once, with forced address changes, to test re-identification.
3. Temperature (5–40 °C) and battery-voltage (4.2–3.4 V) sweeps.
4. An nRF52840 board for comparison.
5. Randomised offset only if a hook is found.

**Scope:** own boards only, in a shielded or BLE-quiet room. Recordings are anonymised and raw
captures deleted.

**What would change the design:**
* **Few pairs within 2 σ:** COURIER is confirmed as a publicly trackable role. The UI should say
  so when a COURIER is enabled.
* **Many collisions:** helpful, but not privacy. Temperature and content still give an observer
  more features.
* **A working internal-cap randomiser on nRF54L:** it becomes a candidate for a v2 COURIER node,
  if it passes E1.

## 7. Changes made to the repository

| File | Change |
|---|---|
| `07_adversarial_review/threat_model.md` | capability A11; property "RF-hardware unlinkability: none for transmitters" |
| `07_adversarial_review/mitigations.md` | physical-layer fingerprinting row; corrected privacy verdict |
| `07_adversarial_review/failure_matrix.md` | SDR observer row |
| `08_verification/test_plan.md` | experiment E-RF |
| `08_verification/evidence_gaps.md` | R12b |
| `09_final/RESEARCH_QUESTIONS.md` | Q11 with the chip-documentation check |
| `09_final/EXECUTIVE_VERDICT.md`, `README.md` | privacy lines corrected |
| `diagrams/13`–`17` | the five diagrams in this note |

## Sources

* Givehchian et al., *Evaluating Physical-Layer BLE Location Tracking Attacks on Mobile Devices*,
  IEEE S&P 2022: [IEEE Xplore](https://ieeexplore.ieee.org/document/9833758),
  [PDF](https://wcsng.ucsd.edu/files/sp22_paper.pdf)
* [sdrtop `research/quartz` README](https://github.com/musithang/sdrtop/blob/main/research%2Fquartz%2FREADME.md)
* [ESP32-S3 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/esp-hardware-design-guidelines-en-master-esp32s3.pdf) (crystal frequency tuning)
* [ESP-IDF Clock Tree, ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/clk_tree.html)
* ESP-IDF source, `components/soc/esp32s3/register`, `components/esp_rom/esp32s3/ld`, `components/esp_phy/include` (searched 2026-11-28)
* [open-esp-radio PR #146](https://github.com/ermacv/open-esp-radio/pull/146) (`phy_freq_offset_set` symbol)
* [nRF52840 Product Specification, CLOCK](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/clock.html)
* [Nordic DevZone: frequency correction per board](https://devzone.nordicsemi.com/f/nordic-q-a/94138/frequency-correction-on-production-line-for-each-boards-to-reduce-the-frequency-offset-issues/397801)
* [Nordic DevZone: nRF52840 load capacitor](https://devzone.nordicsemi.com/f/nordic-q-a/97471/nrf52840-load-capacitor/414315)
* [nRF5340 Product Specification, CLOCK](https://docs.nordicsemi.com/r/bundle/ps_nrf5340/page/chapters/clock/doc/clock.html)
* [nRF54LM20A Product Specification, oscillators](https://docs.nordicsemi.com/r/bundle/ps_nrf54lm20a/page/chapters/oscillators.html-concept_rmw_c5y_2q)
