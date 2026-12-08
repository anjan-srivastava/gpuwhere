# Pricing refresh 2026-12-08 00:03 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=136, unchanged=298, stale=16, retired=0, failed=0, price_rows=143

## e2e-networks

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.35} → {3: 7.37}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 4.98} → {3: 4.99}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: committed {3: 3.74} → {3: 3.75}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/RTX PRO 6000/1x/standard`: committed {3: 2.34} → {3: 2.35}  [REVIEW: pricing]
- STALE `skus/e2e-networks/IN-DEL/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/e2e-networks/IN-DEL/H200/4x/standard.json` — no current source covers H200 4x; left for human review
- Price history: 4 changed observation(s) appended to `data/price-history/e2e-networks.jsonl`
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

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: committed {1: 2.45, 6: 2.45, 12: 1.96} → {1: 2.46, 6: 2.46, 12: 1.96}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.06 → 3.07  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: committed {1: 2.13, 6: 2.13, 12: 1.7} → {1: 2.14, 6: 2.14, 12: 1.7}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/L40S/1x/standard`: on_demand 1.58 → 1.59  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/1x/standard`: on_demand 2.7 → 2.71  [REVIEW: pricing]; committed {1: 2.16, 6: 2.16, 12: 1.73} → {1: 2.17, 6: 2.17, 12: 1.74}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.7 → 2.71  [REVIEW: pricing]; committed {1: 2.16, 6: 2.16, 12: 1.73} → {1: 2.17, 6: 2.17, 12: 1.73}  [REVIEW: pricing]
- Price history: 5 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.35 → 4.36  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.17, 6: 7.66, 12: 6.13} → {1: 8.2, 6: 7.68, 12: 6.15}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.17, 6: 7.66, 12: 6.13} → {1: 8.2, 6: 7.68, 12: 6.15}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.13, 6: 5.75, 12: 4.6} → {1: 6.15, 6: 5.76, 12: 4.61}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.09, 6: 3.83, 12: 3.07} → {1: 4.1, 6: 3.84, 12: 3.07}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.61, 6: 2.45, 12: 2.3} → {1: 2.61, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.61, 6: 2.45, 12: 2.3} → {1: 2.61, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.61, 6: 2.45, 12: 2.3} → {1: 2.61, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.61, 6: 2.45, 12: 2.3} → {1: 2.61, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/1x/standard`: on_demand 1.33 → 1.34  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/2x/standard`: committed {1: 0.78, 6: 0.7, 12: 0.63} → {1: 0.78, 6: 0.71, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/4x/standard`: on_demand 1.3 → 1.31  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/1x/standard`: committed {1: 2.36, 6: 2.12, 12: 1.76} → {1: 2.36, 6: 2.12, 12: 1.77}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.91 → 2.92  [REVIEW: pricing]; committed {1: 2.31, 6: 2.05, 12: 1.69} → {1: 2.31, 6: 2.06, 12: 1.7}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: on_demand 2.89 → 2.9  [REVIEW: pricing]; committed {1: 2.28, 6: 2.03, 12: 1.68} → {1: 2.29, 6: 2.04, 12: 1.68}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: committed {1: 2.26, 6: 2.01, 12: 1.66} → {1: 2.27, 6: 2.02, 12: 1.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.54 → 3.55  [REVIEW: pricing]; committed {1: 3.18, 6: 2.83, 12: 2.36} → {1: 3.19, 6: 2.84, 12: 2.36}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.5 → 3.51  [REVIEW: pricing]; committed {1: 3.12, 6: 2.74, 12: 2.26} → {1: 3.13, 6: 2.75, 12: 2.26}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: on_demand 3.47 → 3.48  [REVIEW: pricing]; committed {1: 3.09, 6: 2.72, 12: 2.24} → {1: 3.1, 6: 2.72, 12: 2.24}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.43 → 3.44  [REVIEW: pricing]; committed {1: 3.06, 6: 2.69, 12: 2.21} → {1: 3.06, 6: 2.69, 12: 2.22}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: on_demand 2.13 → 2.14  [REVIEW: pricing]; committed {1: 2.11, 6: 2.09, 12: 2.01} → {1: 2.11, 6: 2.09, 12: 2.02}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: committed {1: 2.06, 6: 2.02, 12: 1.93} → {1: 2.07, 6: 2.03, 12: 1.94}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: committed {1: 2.04, 6: 2.0, 12: 1.91} → {1: 2.05, 6: 2.0, 12: 1.92}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: on_demand 2.06 → 2.07  [REVIEW: pricing]; committed {1: 2.02, 6: 1.98, 12: 1.89} → {1: 2.03, 6: 1.98, 12: 1.9}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/1x/standard`: committed {1: 0.87, 6: 0.74, 12: 0.63} → {1: 0.87, 6: 0.74, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: committed {1: 2.33, 6: 1.95, 12: 1.61} → {1: 2.34, 6: 1.95, 12: 1.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.17 → 3.18  [REVIEW: pricing]; committed {1: 2.29, 6: 1.88, 12: 1.55} → {1: 2.29, 6: 1.89, 12: 1.56}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: on_demand 3.14 → 3.15  [REVIEW: pricing]; committed {1: 2.26, 6: 1.86, 12: 1.54} → {1: 2.27, 6: 1.87, 12: 1.54}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/8x/standard`: on_demand 3.11 → 3.12  [REVIEW: pricing]; committed {1: 2.24, 6: 1.84, 12: 1.52} → {1: 2.25, 6: 1.85, 12: 1.53}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 34 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.25 → 5.26  [REVIEW: pricing]; committed {3: 5.1, 6: 4.53, 12: 4.03, 36: 3.81, 48: 3.62} → {3: 5.12, 6: 4.54, 12: 4.04, 36: 3.82, 48: 3.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.71 → 5.72  [REVIEW: pricing]; committed {3: 5.55, 6: 4.92, 12: 4.38, 36: 4.15, 48: 3.94} → {3: 5.56, 6: 4.94, 12: 4.39, 36: 4.16, 48: 3.95}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: on_demand 5.54 → 5.56  [REVIEW: pricing]; committed {3: 5.39, 6: 4.78, 12: 4.25, 36: 4.03, 48: 3.82} → {3: 5.4, 6: 4.79, 12: 4.26, 36: 4.04, 48: 3.83}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: on_demand 3.16 → 3.17  [REVIEW: pricing]; committed {3: 3.07, 6: 2.72, 12: 2.42, 36: 2.29, 48: 2.18} → {3: 3.08, 6: 2.73, 12: 2.43, 36: 2.3, 48: 2.18}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.32 → 4.34  [REVIEW: pricing]; committed {3: 4.21, 6: 3.73, 12: 3.31, 36: 3.14, 48: 2.99} → {3: 4.22, 6: 3.74, 12: 3.32, 36: 3.15, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.69 → 4.7  [REVIEW: pricing]; committed {3: 4.56, 6: 4.04, 12: 3.59, 36: 3.41, 48: 3.24} → {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.85 → 4.86  [REVIEW: pricing]; committed {3: 4.71, 6: 4.18, 12: 3.72, 36: 3.53, 48: 3.34} → {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.54, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.33 → 4.34  [REVIEW: pricing]; committed {3: 4.21, 6: 3.73, 12: 3.32, 36: 3.14, 48: 2.98} → {3: 4.22, 6: 3.74, 12: 3.33, 36: 3.15, 48: 2.99}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.69 → 4.7  [REVIEW: pricing]; committed {3: 4.56, 6: 4.04, 12: 3.6, 36: 3.41, 48: 3.24} → {3: 4.57, 6: 4.05, 12: 3.61, 36: 3.42, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.85 → 4.86  [REVIEW: pricing]; committed {3: 4.72, 6: 4.18, 12: 3.72, 36: 3.52, 48: 3.35} → {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.11 → 5.12  [REVIEW: pricing]; committed {3: 4.97, 6: 4.41, 12: 3.92, 36: 3.71, 48: 3.53} → {3: 4.98, 6: 4.42, 12: 3.93, 36: 3.72, 48: 3.54}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: on_demand 5.84 → 5.86  [REVIEW: pricing]; committed {3: 5.67, 6: 5.03, 12: 4.47, 36: 4.24, 48: 4.03} → {3: 5.69, 6: 5.05, 12: 4.49, 36: 4.25, 48: 4.04}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.85 → 4.87  [REVIEW: pricing]; committed {3: 4.72, 6: 4.18, 12: 3.72, 36: 3.52, 48: 3.35} → {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: on_demand 2.15 → 2.16  [REVIEW: pricing]; committed {3: 2.09, 6: 1.86, 12: 1.65, 36: 1.56, 48: 1.48} → {3: 2.09, 6: 1.87, 12: 1.65, 36: 1.56, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: on_demand 2.34 → 2.35  [REVIEW: pricing]; committed {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.61} → {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.7, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: on_demand 2.43 → 2.44  [REVIEW: pricing]; committed {3: 2.36, 6: 2.1, 12: 1.86, 36: 1.76, 48: 1.68} → {3: 2.36, 6: 2.1, 12: 1.87, 36: 1.77, 48: 1.68}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: committed {3: 2.44, 6: 2.16, 12: 1.93, 36: 1.83, 48: 1.73} → {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: on_demand 2.15 → 2.16  [REVIEW: pricing]; committed {3: 2.09, 6: 1.86, 12: 1.65, 36: 1.56, 48: 1.48} → {3: 2.1, 6: 1.86, 12: 1.66, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: on_demand 2.34 → 2.35  [REVIEW: pricing]; committed {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.62} → {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: on_demand 2.51 → 2.52  [REVIEW: pricing]; committed {3: 2.44, 6: 2.17, 12: 1.93, 36: 1.82, 48: 1.73} → {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: on_demand 1.04 → 1.05  [REVIEW: pricing]; committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.01, 6: 0.91, 12: 0.8, 36: 0.75, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d16-l4-1x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.91, 48: 0.87} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: on_demand 1.04 → 1.05  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-d32-l4-2x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: on_demand 1.26 → 1.27  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-h48-l4-4x-olu`: on_demand 1.15 → 1.16  [REVIEW: pricing]; committed {3: 1.12, 6: 0.99, 12: 0.88, 36: 0.84, 48: 0.8} → {3: 1.12, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8}  [REVIEW: pricing]
- Price history: 28 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.6 → 4.62  [REVIEW: pricing]; committed {6: 4.09, 12: 3.79, 24: 3.38} → {6: 4.1, 12: 3.8, 24: 3.39}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: on_demand 2.56 → 2.57  [REVIEW: pricing]; committed {6: 2.15, 12: 1.95, 24: 1.74} → {6: 2.16, 12: 1.95, 24: 1.75}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.09 → 5.1  [REVIEW: pricing]; committed {6: 5.09, 12: 5.09, 24: 5.09, 36: 4.07, 48: 3.4, 60: 3.0} → {6: 5.1, 12: 5.1, 24: 5.1, 36: 4.08, 48: 3.41, 60: 3.01}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.3, 24: 12.26, 36: 9.71, 48: 8.17, 60: 6.64} → {12: 14.34, 24: 12.29, 36: 9.74, 48: 8.2, 60: 6.65}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.41 → 6.43  [REVIEW: pricing]; committed {1: 5.79, 3: 5.61, 6: 5.5, 12: 5.32} → {1: 5.8, 3: 5.63, 6: 5.51, 12: 5.34}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.32 → 6.34  [REVIEW: pricing]; committed {1: 5.69, 3: 5.52, 6: 5.41, 12: 5.24} → {1: 5.71, 3: 5.54, 6: 5.42, 12: 5.25}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.29 → 6.31  [REVIEW: pricing]; committed {1: 5.67, 3: 5.5, 6: 5.38, 12: 5.21} → {1: 5.68, 3: 5.51, 6: 5.4, 12: 5.23}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: on_demand 3.25 → 3.26  [REVIEW: pricing]; committed {1: 2.62, 3: 2.55, 6: 2.49, 12: 2.41} → {1: 2.63, 3: 2.55, 6: 2.5, 12: 2.42}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.19 → 3.2  [REVIEW: pricing]; committed {1: 2.57, 3: 2.49, 6: 2.44, 12: 2.36} → {1: 2.57, 3: 2.49, 6: 2.44, 12: 2.37}  [REVIEW: pricing]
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
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.7299 (2026-12-07, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.97 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.97 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.97 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.02 → 3.04  [REVIEW: pricing]; committed {1: 2.87} → {1: 2.89}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.02 → 3.04  [REVIEW: pricing]; committed {1: 2.87} → {1: 2.89}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.02 → 3.04  [REVIEW: pricing]; committed {1: 2.87} → {1: 2.89}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.67 → 5.7  [REVIEW: pricing]; committed {1: 5.67} → {1: 5.7}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.67 → 5.7  [REVIEW: pricing]; committed {1: 5.67} → {1: 5.7}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.65 → 1.66  [REVIEW: pricing]; committed {1: 1.65} → {1: 1.66}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.65 → 1.66  [REVIEW: pricing]; committed {1: 1.65} → {1: 1.66}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: on_demand 1.63 → 1.64  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/2x/l40s-180`: on_demand 1.51 → 1.52  [REVIEW: pricing]; committed {1: 1.49} → {1: 1.5}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/4x/l40s-360`: on_demand 1.51 → 1.52  [REVIEW: pricing]; committed {1: 1.49} → {1: 1.5}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/1x/l40s-90`: on_demand 1.51 → 1.52  [REVIEW: pricing]; committed {1: 1.49} → {1: 1.5}  [REVIEW: pricing]
- Price history: 16 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 18.9 → 24.7  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 18.9 → 24.7  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 1.25 → 8.11  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 1.25 → 8.11  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 2.2 → 5.97  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 2.2 → 5.97  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 0.99 → 2.66  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 0.99 → 2.66  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 0.99 → 2.85  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 0.99 → 2.85  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 0.79 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 0.79 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 0.9 → 2.83  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 0.9 → 2.83  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 1.9 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 1.9 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 0.79 → 1.3  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 0.79 → 1.3  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 0.89 → 2.3  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 0.89 → 2.3  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 0.79 → 1.38  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 0.79 → 1.38  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 0.79 → 1.77  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 0.79 → 1.77  [REVIEW: pricing]
- Price history: 24 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B300/1x/30cpu-255gb-268gb`: on_demand 13.71 → 13.85  [REVIEW: pricing]; spot 6.86 → 6.92  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/2x/60cpu-510gb-536gb`: on_demand 13.71 → 13.85  [REVIEW: pricing]; spot 6.86 → 6.92  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/4x/120cpu-1020gb-1072gb`: on_demand 13.71 → 13.85  [REVIEW: pricing]; spot 6.86 → 6.92  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/8x/240cpu-2040gb-2144gb`: on_demand 13.71 → 13.85  [REVIEW: pricing]; spot 6.86 → 6.92  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/30cpu-120gb-80gb`: on_demand 5.56 → 5.62  [REVIEW: pricing]; spot 2.78 → 2.81  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/32cpu-170gb-80gb`: on_demand 5.56 → 5.62  [REVIEW: pricing]; spot 2.78 → 2.81  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/2x/80cpu-340gb-160gb`: on_demand 5.57 → 5.62  [REVIEW: pricing]; spot 2.78 → 2.81  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/4x/176cpu-680gb-320gb`: on_demand 5.56 → 5.62  [REVIEW: pricing]; spot 2.78 → 2.81  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/8x/176cpu-1360gb-640gb`: on_demand 5.56 → 5.62  [REVIEW: pricing]; spot 2.78 → 2.81  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.75 → 1.73  [REVIEW: pricing]; spot 0.88 → 0.87  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.75 → 1.73  [REVIEW: pricing]; spot 0.88 → 0.87  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 3.13 → 3.15  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 3.13 → 3.15  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 3.13 → 3.15  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 3.13 → 3.15  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/1x/20cpu-60gb-48gb`: on_demand 2.0 → 1.96  [REVIEW: pricing]; spot 1.0 → 0.98  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/2x/40cpu-120gb-96gb`: on_demand 2.0 → 1.96  [REVIEW: pricing]; spot 1.0 → 0.98  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/4x/80cpu-240gb-192gb`: on_demand 2.0 → 1.96  [REVIEW: pricing]; spot 1.0 → 0.98  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/8x/160cpu-480gb-384gb`: on_demand 2.0 → 1.96  [REVIEW: pricing]; spot 1.0 → 0.98  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/1x/10cpu-60gb-48gb`: on_demand 0.94 → 0.95  [REVIEW: pricing]; spot 0.47 → 0.48  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/2x/20cpu-120gb-96gb`: on_demand 0.94 → 0.95  [REVIEW: pricing]; spot 0.47 → 0.48  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/4x/40cpu-240gb-192gb`: on_demand 0.94 → 0.95  [REVIEW: pricing]; spot 0.47 → 0.48  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/8x/80cpu-480gb-384gb`: on_demand 0.94 → 0.95  [REVIEW: pricing]; spot 0.47 → 0.48  [REVIEW: pricing]
- Price history: 23 changed observation(s) appended to `data/price-history/verda.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 62976beaebbe
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 a0a534c717ed
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 5b71ef3e091c
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 931e25b967d4
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 580bb811b8f6
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 92a59f76154e
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 06ee9ba19acb
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 301b356477c1
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 8ab84102a567
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 eaf322b3a07f
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 d820ae3b4370
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1547 B sha1 ddd5eeb89822
- `jl gpus --json` 3240 B sha1 4a2a57c8a13d
- `https://jarvislabs.ai/pricing` 166809 B sha1 dd0497f003a3
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 114702 B sha1 dd2db52e5aec
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114036 B sha1 da6b4553ffc0
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 113725 B sha1 18e81bc9630b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 114355 B sha1 25696134c72d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 114290 B sha1 3ded2b8d8300
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 113969 B sha1 814ffe8c1d1c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 113377 B sha1 602e4c252b1e
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 114399 B sha1 4134fa54848f
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 114690 B sha1 d7a02c51d478
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 113798 B sha1 20603ad0a05b
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 113752 B sha1 6832fe43d870
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 114688 B sha1 d9f318852266
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114070 B sha1 5ca0e69424e9
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 113732 B sha1 7d32b6090134
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 114374 B sha1 0e2bd22ae728
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 114318 B sha1 ce3a58035de9
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 113994 B sha1 88de8bf4c21b
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 113393 B sha1 baf6bb4c5a1d
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 114405 B sha1 52333d5e75cc
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 114712 B sha1 376e82d937de
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 113820 B sha1 9dfd1f092e90
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 113751 B sha1 3b7919bda5c3
- `https://neysa.ai/pricing/` 333986 B sha1 19b195658972
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 120560 B sha1 c407e902c9ee
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 5e887084d9b1
- `https://cyfuture.ai/pricing` 523491 B sha1 ffbbf076e686
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 301021 B sha1 a1c4ee8d2f04
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 80e8b4ffdc51
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47031 B sha1 e02823f654ce
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35863 B sha1 54f38d225950
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21644 B sha1 1acbacfdd3b9
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 199fc022c34a
- `https://nebius.com/prices` 282315 B sha1 a4896924490d
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3544 B sha1 855e43df31f1
- `https://api.verda.com/v1/instance-types` 197724 B sha1 818739e44cdc
- `https://www.hyperstack.cloud/gpu-pricing` 235105 B sha1 f80bf7835a79

