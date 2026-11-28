# 09 · Open research questions (ranked by how much they could change the design)

**Q1 — Can a device observe the interference it cannot decode?** (decisive)
Rate control with only decodable neighbours collapses a 1 000-device hall (0.47 vs 0.82,
simulated). Candidates: RSSI energy sampling on idle secondary channels (nRF radio driver),
the controller's truncated-chain status ratio, missed-AUX-after-pointer ratio, or a configured
`κ_INT` from venue type. Experiment: E5(c). If none works, crowd mode needs a conservative fixed
cap (e.g. ≤ 0.5 events/s per device whenever more than ~20 transmitters are decodable), trading
throughput for stability.

**Q2 — Do both target stacks deliver chained, anonymous, non-connectable extended advertising
to the host intact?** E1. Without chaining every crowd number drops by about a third.

**Q3 — What are the real reception and interference radii in a dense crowd?** The ratio sets
spatial reuse; the simulator's `r_rx` sweep moves N = 1 000 results from 0.46 to 1.00. E5 with
near/far receivers; ideally a measurement at an actual event.

**Q4 — ESP32-S3 BLE receive current.** E6. Decides whether H2 is more than a prototype.

**Q5 — Is ESP-NOW v2 a better data link for an ESP32-only population?** E5b.

**Q6 — Content-neutral storage defence that beats a continuous flood.** Group E shows every
tested policy degrades under a continuous flood (Theorem D says some degradation is unavoidable).
Open: admission tied to *physical* scarcity the attacker also pays for (e.g. objects first heard
in ≥ k distinct time windows), and its effect on genuinely rare pamphlets.

**Q7 — Real mobility.** Replace the synthetic city with public encounter traces; measure min-cut
sizes between districts (how many *forwarding* movers connect them).

**Q8 — Author localisation.** How well does "release in crowd" hide first transmitters from a
direction-finding observer? Needs an RF experiment with an attacker array.

**Q9 — Library privacy for couriers.** Is there a cheap way to forward without being
fingerprintable by content (e.g. carrying random subsets, delayed forwarding)? Trades
dissemination speed for privacy; unexplored.

**Q10 — v2 courier sync.** When does a rateless-IBLT connection between two large couriers beat
the carousel on airtime and energy? Only relevant if field libraries exceed ~10⁴ items.

**Q11 — Can a transmitting node hide its radio-hardware fingerprint?** (decides whether COURIER
can ever be private)
Anonymous advertising hides the address, not the crystal: each packet's carrier frequency offset
(CFO) and modulation index, and on Wi-Fi-capable chips such as the ESP32-S3 the I/Q offset, link a
device across time (Givehchian et al., *Evaluating Physical-Layer BLE Location Tracking Attacks on Mobile Devices*, IEEE S&P 2022; sdrtop `quartz`). Questions, in order:
(a) How distinct are ZB-1 boards in practice? Fraction of board pairs within 2 σ of each other in
(ppm, index) space, and drift with temperature and battery voltage — E-RF.
(b) Can firmware add a random per-event carrier offset? BLE allows a carrier offset of about
±150 kHz (±62 ppm at 2.4 GHz), so there is room in principle. **Checked against chip
documentation (2026-11-28): neither v1 chip has a documented way to do it.**
* *ESP32-S3:* the only frequency-offset adjustment Espressif documents is changing the
  **external** crystal load capacitors, set once at board design time and checked with the
  Certification and Test Tool (target ±10 ppm). The public register headers (`soc/esp32s3`) and
  `esp_phy` API have no 40 MHz crystal trim and no carrier-offset call; `SCK_DCAP` trims the slow
  RC clock, not the crystal. The ROM has undocumented PHY routines (`rom_write_chan_freq`,
  `rom_phy_en_hw_set_freq`), and newer Espressif PHY code has a `phy_freq_offset_set` symbol, but
  nothing documents their units or whether the BLE controller tolerates them being changed. On
  ZB-1 the crystal is also **inside the ESP32-S3-MINI-1 module**, so even a hardware trim
  (switched capacitors, a varactor) cannot be added without moving to the bare chip.
* *nRF52840:* the RADIO `FREQUENCY` register is set in **1 MHz** steps, more than six times the
  ±150 kHz tolerance, so it cannot add a small offset. The HFXO has no trim register; Nordic tunes
  frequency only with the external load capacitors. Under SoftDevice or Zephyr the controller owns
  the RADIO peripheral in any case.
* *Later Nordic parts:* the nRF5340 and nRF54L series have **internal, register-selectable HFXO
  load capacitors** (`XOSC32MCAPS` on the nRF5340, `XOSC32M.CONFIG.INTCAP` on the nRF54L). They are
  the most promising lead. Still open: step size in ppm, whether the value can change while the
  HFXO runs or between radio events, and whether a few-ppm step disturbs the BLE controller.
  These need the full register descriptions and a bench test, because the pages fetched did not
  include them.
So for ZB-1 rev 0.1 the answer to (b) is **no** on documented means; it is open for an nRF54L
node. Any scheme must still pass E1 (reception by other nodes ≥ 90 % at 1 m).
(c) Does randomisation also need to cover the modulation index and I/Q imbalance, which a
frequency trim does not touch?
(d) What is the residual: collisions among similar devices make tracking probabilistic; how much
does a large crowd of identical boards help, and how much does content fingerprinting (Q9) add
back?
If (b) has no answer on either chip, the honest statement stays: **only LISTEN is untrackable**,
and COURIER is a public role.

Sources for Q11: [Givehchian et al., S&P 2022 (PDF)](https://wcsng.ucsd.edu/files/sp22_paper.pdf);
[sdrtop quartz](https://github.com/musithang/sdrtop/blob/main/research%2Fquartz%2FREADME.md);
[ESP32-S3 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/esp-hardware-design-guidelines-en-master-esp32s3.pdf) (crystal tuning);
[nRF52840 CLOCK](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/clock.html);
[Nordic DevZone: per-board frequency correction](https://devzone.nordicsemi.com/f/nordic-q-a/94138/frequency-correction-on-production-line-for-each-boards-to-reduce-the-frequency-offset-issues/397801);
[nRF5340 CLOCK](https://docs.nordicsemi.com/r/bundle/ps_nrf5340/page/chapters/clock/doc/clock.html);
[nRF54LM20A oscillators](https://docs.nordicsemi.com/r/bundle/ps_nrf54lm20a/page/chapters/oscillators.html-concept_rmw_c5y_2q).
