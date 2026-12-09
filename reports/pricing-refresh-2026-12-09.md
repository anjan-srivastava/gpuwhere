# Pricing refresh 2026-12-09 00:02 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=102, unchanged=332, stale=16, retired=0, failed=0, price_rows=114

## e2e-networks

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.37} → {3: 7.38}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 4.99} → {3: 5.0}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: spot 0.75 → 0.76  [REVIEW: pricing]; committed {3: 3.75} → {3: 3.76}  [REVIEW: pricing]
- STALE `skus/e2e-networks/IN-DEL/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/e2e-networks/IN-DEL/H200/4x/standard.json` — no current source covers H200 4x; left for human review
- Price history: 3 changed observation(s) appended to `data/price-history/e2e-networks.jsonl`
- Listed but not a SKU: Monthly/annual GPU plans: 'Contact Sales' (feed termPricing).

## jarvislabs

- STALE `skus/jarvislabs/EU1/H100/1x/standard.json` — no current source covers H100 1x; left for human review
- STALE `skus/jarvislabs/EU1/H100/2x/standard.json` — no current source covers H100 2x; left for human review
- STALE `skus/jarvislabs/EU1/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/jarvislabs/EU1/H100/8x/standard.json` — no current source covers H100 8x; left for human review
- STALE `skus/jarvislabs/EU1/H200/1x/standard.json` — no current source covers H200 1x; left for human review
- STALE `skus/jarvislabs/EU1/H200/2x/standard.json` — no current source covers H200 2x; left for human review
- STALE `skus/jarvislabs/EU1/H200/4x/standard.json` — no current source covers H200 4x; left for human review
- STALE `skus/jarvislabs/EU1/H200/8x/standard.json` — no current source covers H200 8x; left for human review

## acecloud

- no changes
- Listed but not a SKU: RTX 8000 is listed in the AceCloud GPU menu without a plan page or specs; no accelerator file, so not modelled.

## neysa

- no changes

## nxtgen

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: on_demand 3.07 → 3.08  [REVIEW: pricing]; committed {1: 2.46, 6: 2.46, 12: 1.96} → {1: 2.46, 6: 2.46, 12: 1.97}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H200/8x/standard`: committed {1: 2.45, 6: 2.45, 12: 1.96} → {1: 2.46, 6: 2.46, 12: 1.97}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: on_demand 2.66 → 2.67  [REVIEW: pricing]; committed {1: 2.14, 6: 2.14, 12: 1.7} → {1: 2.14, 6: 2.14, 12: 1.71}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/L40S/1x/standard`: committed {1: 1.27, 6: 1.27, 12: 1.01} → {1: 1.28, 6: 1.28, 12: 1.02}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.71 → 2.72  [REVIEW: pricing]; committed {1: 2.17, 6: 2.17, 12: 1.73} → {1: 2.17, 6: 2.17, 12: 1.74}  [REVIEW: pricing]
- Price history: 5 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.36 → 4.37  [REVIEW: pricing]
- CHANGED `leapswitch/IN/RTX PRO 6000/1x/standard`: on_demand 1.97 → 1.98  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.2, 6: 7.68, 12: 6.15} → {1: 8.21, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.2, 6: 7.68, 12: 6.15} → {1: 8.21, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.15, 6: 5.76, 12: 4.61} → {1: 6.16, 6: 5.77, 12: 4.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.1, 6: 3.84, 12: 3.07} → {1: 4.11, 6: 3.85, 12: 3.08}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.31} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.31} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.31} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.31} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/8x/standard`: on_demand 1.29 → 1.3  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/1x/standard`: on_demand 2.95 → 2.96  [REVIEW: pricing]; committed {1: 2.36, 6: 2.12, 12: 1.77} → {1: 2.37, 6: 2.13, 12: 1.77}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.92 → 2.93  [REVIEW: pricing]; committed {1: 2.31, 6: 2.06, 12: 1.7} → {1: 2.32, 6: 2.06, 12: 1.7}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: on_demand 2.86 → 2.87  [REVIEW: pricing]; committed {1: 2.27, 6: 2.02, 12: 1.66} → {1: 2.27, 6: 2.02, 12: 1.67}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.55 → 3.56  [REVIEW: pricing]; committed {1: 3.19, 6: 2.84, 12: 2.36} → {1: 3.2, 6: 2.84, 12: 2.37}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.51 → 3.52  [REVIEW: pricing]; committed {1: 3.13, 6: 2.75, 12: 2.26} → {1: 3.13, 6: 2.76, 12: 2.27}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: committed {1: 3.1, 6: 2.72, 12: 2.24} → {1: 3.1, 6: 2.73, 12: 2.25}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.44 → 3.45  [REVIEW: pricing]; committed {1: 3.06, 6: 2.69, 12: 2.22} → {1: 3.07, 6: 2.7, 12: 2.22}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/4x/standard`: committed {1: 0.51, 6: 0.44, 12: 0.39} → {1: 0.51, 6: 0.45, 12: 0.39}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: committed {1: 2.11, 6: 2.09, 12: 2.02} → {1: 2.12, 6: 2.1, 12: 2.02}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: on_demand 2.11 → 2.12  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: on_demand 2.09 → 2.1  [REVIEW: pricing]; committed {1: 2.05, 6: 2.0, 12: 1.92} → {1: 2.05, 6: 2.01, 12: 1.92}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: committed {1: 2.03, 6: 1.98, 12: 1.9} → {1: 2.03, 6: 1.99, 12: 1.9}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/1x/standard`: committed {1: 0.87, 6: 0.74, 12: 0.64} → {1: 0.88, 6: 0.75, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/2x/standard`: committed {1: 0.86, 6: 0.72, 12: 0.61} → {1: 0.86, 6: 0.72, 12: 0.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: on_demand 3.21 → 3.22  [REVIEW: pricing]; committed {1: 2.34, 6: 1.95, 12: 1.62} → {1: 2.34, 6: 1.96, 12: 1.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.18 → 3.19  [REVIEW: pricing]; committed {1: 2.29, 6: 1.89, 12: 1.56} → {1: 2.3, 6: 1.89, 12: 1.56}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: committed {1: 2.27, 6: 1.87, 12: 1.54} → {1: 2.27, 6: 1.87, 12: 1.55}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 33 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.26 → 5.27  [REVIEW: pricing]; committed {3: 5.12, 6: 4.54, 12: 4.04, 36: 3.82, 48: 3.63} → {3: 5.13, 6: 4.55, 12: 4.04, 36: 3.83, 48: 3.64}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.72 → 5.74  [REVIEW: pricing]; committed {3: 5.56, 6: 4.94, 12: 4.39, 36: 4.16, 48: 3.95} → {3: 5.58, 6: 4.95, 12: 4.4, 36: 4.17, 48: 3.96}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: on_demand 5.56 → 5.57  [REVIEW: pricing]; committed {3: 5.4, 6: 4.79, 12: 4.26, 36: 4.04, 48: 3.83} → {3: 5.41, 6: 4.8, 12: 4.27, 36: 4.04, 48: 3.84}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: committed {3: 3.08, 6: 2.73, 12: 2.43, 36: 2.3, 48: 2.18} → {3: 3.08, 6: 2.73, 12: 2.43, 36: 2.3, 48: 2.19}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: committed {3: 4.22, 6: 3.74, 12: 3.32, 36: 3.15, 48: 3.0} → {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.7 → 4.71  [REVIEW: pricing]; committed {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.25} → {3: 4.58, 6: 4.06, 12: 3.61, 36: 3.43, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.86 → 4.87  [REVIEW: pricing]; committed {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.54, 48: 3.35} → {3: 4.73, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.34 → 4.35  [REVIEW: pricing]; committed {3: 4.22, 6: 3.74, 12: 3.33, 36: 3.15, 48: 2.99} → {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.7 → 4.71  [REVIEW: pricing]; committed {3: 4.57, 6: 4.05, 12: 3.61, 36: 3.42, 48: 3.25} → {3: 4.58, 6: 4.06, 12: 3.61, 36: 3.43, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.86 → 4.87  [REVIEW: pricing]; committed {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36} → {3: 4.74, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.37}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.12 → 5.13  [REVIEW: pricing]; committed {3: 4.98, 6: 4.42, 12: 3.93, 36: 3.72, 48: 3.54} → {3: 4.99, 6: 4.43, 12: 3.94, 36: 3.73, 48: 3.54}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: on_demand 5.86 → 5.87  [REVIEW: pricing]; committed {3: 5.69, 6: 5.05, 12: 4.49, 36: 4.25, 48: 4.04} → {3: 5.7, 6: 5.06, 12: 4.5, 36: 4.26, 48: 4.05}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.87 → 4.88  [REVIEW: pricing]; committed {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36} → {3: 4.74, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: committed {3: 2.09, 6: 1.87, 12: 1.65, 36: 1.56, 48: 1.49} → {3: 2.1, 6: 1.87, 12: 1.65, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: on_demand 2.35 → 2.36  [REVIEW: pricing]; committed {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.7, 48: 1.62} → {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: committed {3: 2.36, 6: 2.1, 12: 1.87, 36: 1.77, 48: 1.68} → {3: 2.37, 6: 2.11, 12: 1.87, 36: 1.77, 48: 1.69}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: on_demand 2.51 → 2.52  [REVIEW: pricing]; committed {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74} → {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.84, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: on_demand 2.35 → 2.36  [REVIEW: pricing]; committed {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62} → {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74} → {3: 2.45, 6: 2.18, 12: 1.93, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d8-l4-1x-olu`: committed {3: 0.94, 6: 0.84, 12: 0.74, 36: 0.7, 48: 0.67} → {3: 0.94, 6: 0.84, 12: 0.75, 36: 0.7, 48: 0.67}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: committed {3: 1.01, 6: 0.91, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.02, 6: 0.91, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: committed {3: 1.02, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.02, 6: 0.9, 12: 0.81, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87} → {3: 1.23, 6: 1.1, 12: 0.97, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-d48-l4-4x-olu`: committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-h48-l4-4x-olu`: committed {3: 1.12, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8} → {3: 1.13, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8}  [REVIEW: pricing]
- Price history: 28 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.62 → 4.63  [REVIEW: pricing]; committed {6: 4.1, 12: 3.8, 24: 3.39} → {6: 4.11, 12: 3.8, 24: 3.39}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: committed {6: 2.16, 12: 1.95, 24: 1.75} → {6: 2.16, 12: 1.96, 24: 1.75}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.1 → 5.11  [REVIEW: pricing]; committed {6: 5.1, 12: 5.1, 24: 5.1, 36: 4.08, 48: 3.41, 60: 3.01} → {6: 5.11, 12: 5.11, 24: 5.11, 36: 4.08, 48: 3.41, 60: 3.01}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.34, 24: 12.29, 36: 9.74, 48: 8.2, 60: 6.65} → {12: 14.37, 24: 12.32, 36: 9.76, 48: 8.21, 60: 6.67}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.43 → 6.44  [REVIEW: pricing]; committed {1: 5.8, 3: 5.63, 6: 5.51, 12: 5.34} → {1: 5.81, 3: 5.64, 6: 5.52, 12: 5.35}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.34 → 6.35  [REVIEW: pricing]; committed {1: 5.71, 3: 5.54, 6: 5.42, 12: 5.25} → {1: 5.72, 3: 5.55, 6: 5.44, 12: 5.26}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.31 → 6.32  [REVIEW: pricing]; committed {1: 5.68, 3: 5.51, 6: 5.4, 12: 5.23} → {1: 5.69, 3: 5.52, 6: 5.41, 12: 5.24}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: committed {1: 2.63, 3: 2.55, 6: 2.5, 12: 2.42} → {1: 2.64, 3: 2.56, 6: 2.5, 12: 2.43}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: committed {1: 2.57, 3: 2.49, 6: 2.44, 12: 2.37} → {1: 2.58, 3: 2.5, 6: 2.45, 12: 2.37}  [REVIEW: pricing]
- Price history: 9 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

## krutrim-cloud

- no changes
- Listed but not a SKU: Spliced (fractional) GPUs: not a whole-GPU shape

## microsoft-azure

- no changes
- WARNING: unmapped Azure GPU size Standard_ND128isr_NDR_GB200_v6 in southindia; add it to SKUS
- Listed but not a SKU: NVadsA10v5_Type1 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV12ads_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV18ads_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36adms_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36ads_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV6ads_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV72ads_A10_v5 (centralindia): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: NVadsA10v5_Type1 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV12ads_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV18ads_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36adms_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36ads_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV6ads_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV72ads_A10_v5 (jioindiawest): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: NVadsA10v5_Type1 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV12ads_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV18ads_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36adms_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV36ads_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV6ads_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled
- Listed but not a SKU: Standard_NV72ads_A10_v5 (jioindiacentral): A10 size (fractional or no A10 accelerator spec), not modelled

## aws

- no changes
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.5401 (2026-12-08, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.99 → 2.98  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.99 → 2.98  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.99 → 2.98  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: committed {1: 2.89} → {1: 2.88}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: committed {1: 2.89} → {1: 2.88}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.7 → 5.69  [REVIEW: pricing]; committed {1: 5.7} → {1: 5.69}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.7 → 5.69  [REVIEW: pricing]; committed {1: 5.7} → {1: 5.69}  [REVIEW: pricing]
- Price history: 12 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
- Listed but not a SKU: a10-180: A10 has no accelerator spec in the catalogue
- Listed but not a SKU: a10-45: A10 has no accelerator spec in the catalogue
- Listed but not a SKU: a10-90: A10 has no accelerator spec in the catalogue
- Listed but not a SKU: b300-1920: B300 HGX has no accelerator spec in the catalogue
- Listed but not a SKU: g1-15: GEFORCE GTX 1060 has no accelerator spec in the catalogue
- Listed but not a SKU: g1-30: GEFORCE GTX 1060 has no accelerator spec in the catalogue
- Listed but not a SKU: g2-15: GEFORCE GTX 1070 has no accelerator spec in the catalogue
- Listed but not a SKU: g2-30: GEFORCE GTX 1070 has no accelerator spec in the catalogue
- Listed but not a SKU: g3-120: GEFORCE GTX 1080 TI has no accelerator spec in the catalogue
- Listed but not a SKU: g3-30: GEFORCE GTX 1080 TI has no accelerator spec in the catalogue
- Listed but not a SKU: rtx5000-28: QUADRO-RTX5000 has no accelerator spec in the catalogue
- Listed but not a SKU: rtx5000-56: QUADRO-RTX5000 has no accelerator spec in the catalogue
- Listed but not a SKU: rtx5000-84: QUADRO-RTX5000 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-180: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-45: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-90: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-le-180: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-le-45: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t1-le-90: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: t2-180: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: t2-45: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: t2-90: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: t2-le-180: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: t2-le-45: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: t2-le-90: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: win-g1-15: GEFORCE GTX 1060 has no accelerator spec in the catalogue
- Listed but not a SKU: win-g1-30: GEFORCE GTX 1060 has no accelerator spec in the catalogue
- Listed but not a SKU: win-g2-15: GEFORCE GTX 1070 has no accelerator spec in the catalogue
- Listed but not a SKU: win-g2-30: GEFORCE GTX 1070 has no accelerator spec in the catalogue
- Listed but not a SKU: win-g3-120: GEFORCE GTX 1080 TI has no accelerator spec in the catalogue
- Listed but not a SKU: win-g3-30: GEFORCE GTX 1080 TI has no accelerator spec in the catalogue
- Listed but not a SKU: win-t1-180: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: win-t1-45: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: win-t1-90: TESLA V100 has no accelerator spec in the catalogue
- Listed but not a SKU: win-t2-180: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: win-t2-45: TESLA V100S has no accelerator spec in the catalogue
- Listed but not a SKU: win-t2-90: TESLA V100S has no accelerator spec in the catalogue

## nebius

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 24.7 → 19.95  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 24.7 → 19.95  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 8.11 → 9.45  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 8.11 → 9.45  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 5.97 → 7.22  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 5.97 → 7.22  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 2.66 → 3.41  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 2.66 → 3.41  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 2.85 → 4.87  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 2.85 → 4.87  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 2.1 → 2.43  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 2.1 → 2.43  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.83 → 2.35  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.83 → 2.35  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 2.5 → 2.26  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 2.5 → 2.26  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 1.3 → 1.88  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 1.3 → 1.88  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.3 → 2.16  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.3 → 2.16  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.38 → 1.75  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.38 → 1.75  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.77 → 1.98  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.77 → 1.98  [REVIEW: pricing]
- Price history: 24 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- no changes
- Listed but not a SKU: 1x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 2x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 4x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 1x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 2x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 4x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 8x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 1x RTX PRO 4500 32GB: no accelerator file for this SKU

## hyperstack

- no changes

## Fetched

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 c98e92a82ba6
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 eca3f77e6391
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 b148f11aac4f
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 a31416b3d4ce
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 9042a46d8659
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 fb07fa09c8b2
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 91224ec24878
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 ceef9de25686
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 431451fafef5
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 fc97bde5e44c
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 d56b2a3edd03
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1547 B sha1 c46f7200cbf2
- `jl gpus --json` 3240 B sha1 77f1321e78f6
- `https://jarvislabs.ai/pricing` 166809 B sha1 09fa30df9f13
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 114702 B sha1 95d19561bd75
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114036 B sha1 1ed466295438
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 113725 B sha1 f262e1d0dfe5
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 114355 B sha1 45a119f3264c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 114290 B sha1 05b9933f6dfe
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 113969 B sha1 47c5439e79d6
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 113377 B sha1 58341e786509
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 114399 B sha1 15d8c5a0c219
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 114690 B sha1 82c463b57ff4
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 113798 B sha1 2ea76c0f5a67
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 113752 B sha1 28ce7e59fab1
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 114688 B sha1 472407a8bbc6
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114070 B sha1 e83d713f23c5
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 113732 B sha1 2a10c52badd1
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 114374 B sha1 3069ccae238b
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 114318 B sha1 7984967445ea
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 113994 B sha1 bb76c9b72353
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 113393 B sha1 142a295c0faa
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 114405 B sha1 254ed7f7e529
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 114712 B sha1 5c68b3020588
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 113820 B sha1 93f36234a38b
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 113751 B sha1 bf0e653a606a
- `https://neysa.ai/pricing/` 342375 B sha1 09ec57df5da7
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 120560 B sha1 c407e902c9ee
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 2659a8fbce9d
- `https://cyfuture.ai/pricing` 523491 B sha1 7a893ec3b990
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 301021 B sha1 a1c4ee8d2f04
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47031 B sha1 ddea886c3f21
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35883 B sha1 6b7e929b40d7
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21553 B sha1 a5a91d426186
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 199fc022c34a
- `https://nebius.com/prices` 288519 B sha1 33ac48c97537
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3546 B sha1 aaac2eb27d94
- `https://api.verda.com/v1/instance-types` 197724 B sha1 818739e44cdc
- `https://www.hyperstack.cloud/gpu-pricing` 230978 B sha1 ed8228cee97e

