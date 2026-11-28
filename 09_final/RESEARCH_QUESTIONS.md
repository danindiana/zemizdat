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
(b) Can firmware add a random per-event carrier offset? Candidates: the ESP32-S3 crystal
load-capacitance / frequency-trim registers (if the BLE controller exposes them), and on the
nRF52840 a per-event offset in the RADIO peripheral's frequency setting (the HFXO must stay the
radio clock). BLE receivers tolerate about
±150 kHz (±62 ppm at 2.4 GHz), which leaves room to randomise a few ppm per event *if* the
controller allows it. Must not break reception by other ZB-1 nodes (E1 pass rate).
(c) Does randomisation also need to cover the modulation index and I/Q imbalance, which a
frequency trim does not touch?
(d) What is the residual: collisions among similar devices make tracking probabilistic; how much
does a large crowd of identical boards help, and how much does content fingerprinting (Q9) add
back?
If (b) has no answer on either chip, the honest statement stays: **only LISTEN is untrackable**,
and COURIER is a public role.

Sources for Q11: [Givehchian et al., S&P 2022 (PDF)](https://wcsng.ucsd.edu/files/sp22_paper.pdf);
[sdrtop quartz](https://github.com/musithang/sdrtop/blob/main/research%2Fquartz%2FREADME.md).
