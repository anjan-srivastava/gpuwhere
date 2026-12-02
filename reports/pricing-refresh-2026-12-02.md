# Pricing refresh 2026-12-02 00:02 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=176, unchanged=258, stale=16, retired=0, failed=0, price_rows=182

## e2e-networks

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.34} → {3: 7.38}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 4.97} → {3: 5.0}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: spot 0.75 → 0.76  [REVIEW: pricing]; committed {3: 3.74} → {3: 3.76}  [REVIEW: pricing]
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

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: on_demand 3.06 → 3.08  [REVIEW: pricing]; committed {1: 2.45, 6: 2.45, 12: 1.96} → {1: 2.46, 6: 2.46, 12: 1.97}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.06 → 3.08  [REVIEW: pricing]; committed {1: 2.45, 6: 2.45, 12: 1.96} → {1: 2.46, 6: 2.46, 12: 1.97}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: on_demand 2.66 → 2.67  [REVIEW: pricing]; committed {1: 2.13, 6: 2.13, 12: 1.7} → {1: 2.14, 6: 2.14, 12: 1.71}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/L40S/1x/standard`: on_demand 1.58 → 1.59  [REVIEW: pricing]; committed {1: 1.27, 6: 1.27, 12: 1.01} → {1: 1.28, 6: 1.28, 12: 1.02}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/1x/standard`: on_demand 2.7 → 2.71  [REVIEW: pricing]; committed {1: 2.16, 6: 2.16, 12: 1.73} → {1: 2.17, 6: 2.17, 12: 1.74}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.7 → 2.72  [REVIEW: pricing]; committed {1: 2.16, 6: 2.16, 12: 1.73} → {1: 2.17, 6: 2.17, 12: 1.74}  [REVIEW: pricing]
- Price history: 6 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.35 → 4.37  [REVIEW: pricing]
- CHANGED `leapswitch/IN/RTX PRO 6000/1x/standard`: on_demand 1.97 → 1.98  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.17, 6: 7.66, 12: 6.13} → {1: 8.22, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.17, 6: 7.66, 12: 6.13} → {1: 8.22, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.13, 6: 5.75, 12: 4.6} → {1: 6.16, 6: 5.78, 12: 4.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.09, 6: 3.83, 12: 3.06} → {1: 4.11, 6: 3.85, 12: 3.08}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.6, 6: 2.45, 12: 2.3} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.6, 6: 2.45, 12: 2.3} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.6, 6: 2.45, 12: 2.3} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: on_demand 2.76 → 2.77  [REVIEW: pricing]; committed {1: 2.6, 6: 2.45, 12: 2.3} → {1: 2.62, 6: 2.46, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/1x/standard`: on_demand 1.33 → 1.34  [REVIEW: pricing]; committed {1: 0.8, 6: 0.73, 12: 0.66} → {1: 0.8, 6: 0.74, 12: 0.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/2x/standard`: committed {1: 0.78, 6: 0.7, 12: 0.63} → {1: 0.78, 6: 0.71, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/4x/standard`: on_demand 1.3 → 1.31  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/8x/standard`: on_demand 1.29 → 1.3  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/1x/standard`: on_demand 2.95 → 2.96  [REVIEW: pricing]; committed {1: 2.35, 6: 2.12, 12: 1.76} → {1: 2.37, 6: 2.13, 12: 1.77}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.91 → 2.93  [REVIEW: pricing]; committed {1: 2.31, 6: 2.05, 12: 1.69} → {1: 2.32, 6: 2.06, 12: 1.7}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: on_demand 2.89 → 2.9  [REVIEW: pricing]; committed {1: 2.28, 6: 2.03, 12: 1.67} → {1: 2.29, 6: 2.04, 12: 1.68}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: on_demand 2.86 → 2.87  [REVIEW: pricing]; committed {1: 2.26, 6: 2.01, 12: 1.66} → {1: 2.27, 6: 2.02, 12: 1.67}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.54 → 3.56  [REVIEW: pricing]; committed {1: 3.18, 6: 2.83, 12: 2.35} → {1: 3.2, 6: 2.84, 12: 2.37}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.5 → 3.52  [REVIEW: pricing]; committed {1: 3.12, 6: 2.74, 12: 2.26} → {1: 3.14, 6: 2.76, 12: 2.27}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: on_demand 3.46 → 3.48  [REVIEW: pricing]; committed {1: 3.09, 6: 2.71, 12: 2.24} → {1: 3.1, 6: 2.73, 12: 2.25}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.43 → 3.45  [REVIEW: pricing]; committed {1: 3.05, 6: 2.69, 12: 2.21} → {1: 3.07, 6: 2.7, 12: 2.22}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/4x/standard`: committed {1: 0.51, 6: 0.44, 12: 0.39} → {1: 0.51, 6: 0.45, 12: 0.39}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: on_demand 2.13 → 2.14  [REVIEW: pricing]; committed {1: 2.11, 6: 2.09, 12: 2.01} → {1: 2.12, 6: 2.1, 12: 2.02}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: on_demand 2.11 → 2.12  [REVIEW: pricing]; committed {1: 2.06, 6: 2.02, 12: 1.93} → {1: 2.08, 6: 2.03, 12: 1.94}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: on_demand 2.09 → 2.1  [REVIEW: pricing]; committed {1: 2.04, 6: 2.0, 12: 1.91} → {1: 2.05, 6: 2.01, 12: 1.92}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: on_demand 2.06 → 2.08  [REVIEW: pricing]; committed {1: 2.02, 6: 1.98, 12: 1.89} → {1: 2.03, 6: 1.99, 12: 1.9}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/1x/standard`: committed {1: 0.87, 6: 0.74, 12: 0.63} → {1: 0.88, 6: 0.75, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/2x/standard`: committed {1: 0.86, 6: 0.72, 12: 0.61} → {1: 0.86, 6: 0.72, 12: 0.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: on_demand 3.2 → 3.22  [REVIEW: pricing]; committed {1: 2.33, 6: 1.95, 12: 1.61} → {1: 2.35, 6: 1.96, 12: 1.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.17 → 3.19  [REVIEW: pricing]; committed {1: 2.28, 6: 1.88, 12: 1.55} → {1: 2.3, 6: 1.89, 12: 1.56}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: on_demand 3.14 → 3.15  [REVIEW: pricing]; committed {1: 2.26, 6: 1.86, 12: 1.54} → {1: 2.28, 6: 1.87, 12: 1.55}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/8x/standard`: on_demand 3.11 → 3.12  [REVIEW: pricing]; committed {1: 2.24, 6: 1.84, 12: 1.52} → {1: 2.25, 6: 1.85, 12: 1.53}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 35 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.25 → 5.28  [REVIEW: pricing]; committed {3: 5.1, 6: 4.53, 12: 4.02, 36: 3.81, 48: 3.62} → {3: 5.13, 6: 4.55, 12: 4.05, 36: 3.83, 48: 3.64}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.71 → 5.74  [REVIEW: pricing]; committed {3: 5.55, 6: 4.92, 12: 4.38, 36: 4.15, 48: 3.94} → {3: 5.58, 6: 4.95, 12: 4.4, 36: 4.17, 48: 3.96}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: on_demand 5.54 → 5.57  [REVIEW: pricing]; committed {3: 5.38, 6: 4.78, 12: 4.25, 36: 4.02, 48: 3.82} → {3: 5.41, 6: 4.8, 12: 4.27, 36: 4.05, 48: 3.84}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: on_demand 3.16 → 3.17  [REVIEW: pricing]; committed {3: 3.07, 6: 2.72, 12: 2.42, 36: 2.29, 48: 2.18} → {3: 3.08, 6: 2.74, 12: 2.43, 36: 2.31, 48: 2.19}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.32 → 4.35  [REVIEW: pricing]; committed {3: 4.2, 6: 3.73, 12: 3.31, 36: 3.14, 48: 2.99} → {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.01}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.69 → 4.71  [REVIEW: pricing]; committed {3: 4.56, 6: 4.04, 12: 3.59, 36: 3.41, 48: 3.24} → {3: 4.58, 6: 4.06, 12: 3.61, 36: 3.43, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.85 → 4.88  [REVIEW: pricing]; committed {3: 4.71, 6: 4.18, 12: 3.72, 36: 3.53, 48: 3.34} → {3: 4.73, 6: 4.21, 12: 3.74, 36: 3.55, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.33 → 4.35  [REVIEW: pricing]; committed {3: 4.2, 6: 3.73, 12: 3.32, 36: 3.14, 48: 2.98} → {3: 4.23, 6: 3.75, 12: 3.34, 36: 3.16, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.69 → 4.71  [REVIEW: pricing]; committed {3: 4.56, 6: 4.04, 12: 3.6, 36: 3.41, 48: 3.24} → {3: 4.58, 6: 4.06, 12: 3.62, 36: 3.43, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.85 → 4.88  [REVIEW: pricing]; committed {3: 4.71, 6: 4.18, 12: 3.72, 36: 3.52, 48: 3.35} → {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.54, 48: 3.37}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.11 → 5.13  [REVIEW: pricing]; committed {3: 4.97, 6: 4.41, 12: 3.92, 36: 3.71, 48: 3.53} → {3: 4.99, 6: 4.43, 12: 3.94, 36: 3.73, 48: 3.55}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: on_demand 5.84 → 5.87  [REVIEW: pricing]; committed {3: 5.67, 6: 5.03, 12: 4.47, 36: 4.24, 48: 4.03} → {3: 5.7, 6: 5.06, 12: 4.5, 36: 4.26, 48: 4.05}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.85 → 4.88  [REVIEW: pricing]; committed {3: 4.71, 6: 4.18, 12: 3.72, 36: 3.52, 48: 3.35} → {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.54, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: on_demand 2.15 → 2.16  [REVIEW: pricing]; committed {3: 2.09, 6: 1.86, 12: 1.65, 36: 1.56, 48: 1.48} → {3: 2.1, 6: 1.87, 12: 1.65, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: on_demand 2.34 → 2.36  [REVIEW: pricing]; committed {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.61} → {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: on_demand 2.43 → 2.44  [REVIEW: pricing]; committed {3: 2.35, 6: 2.1, 12: 1.86, 36: 1.76, 48: 1.68} → {3: 2.37, 6: 2.11, 12: 1.87, 36: 1.77, 48: 1.69}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: on_demand 2.51 → 2.52  [REVIEW: pricing]; committed {3: 2.44, 6: 2.16, 12: 1.92, 36: 1.83, 48: 1.73} → {3: 2.45, 6: 2.17, 12: 1.94, 36: 1.84, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: on_demand 2.15 → 2.16  [REVIEW: pricing]; committed {3: 2.09, 6: 1.85, 12: 1.65, 36: 1.56, 48: 1.48} → {3: 2.1, 6: 1.86, 12: 1.66, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: on_demand 2.34 → 2.36  [REVIEW: pricing]; committed {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.62} → {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: on_demand 2.51 → 2.52  [REVIEW: pricing]; committed {3: 2.44, 6: 2.17, 12: 1.92, 36: 1.82, 48: 1.73} → {3: 2.45, 6: 2.18, 12: 1.94, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d8-l4-1x-olu`: committed {3: 0.94, 6: 0.84, 12: 0.74, 36: 0.7, 48: 0.67} → {3: 0.94, 6: 0.84, 12: 0.75, 36: 0.7, 48: 0.67}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: on_demand 1.04 → 1.05  [REVIEW: pricing]; committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.02, 6: 0.91, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d16-l4-1x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.91, 48: 0.87} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: on_demand 1.04 → 1.05  [REVIEW: pricing]; committed {3: 1.02, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.02, 6: 0.9, 12: 0.81, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-d32-l4-2x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: on_demand 1.26 → 1.27  [REVIEW: pricing]; committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87} → {3: 1.23, 6: 1.1, 12: 0.97, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-d48-l4-4x-olu`: committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-h48-l4-4x-olu`: on_demand 1.15 → 1.16  [REVIEW: pricing]; committed {3: 1.12, 6: 0.99, 12: 0.88, 36: 0.84, 48: 0.8} → {3: 1.13, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8}  [REVIEW: pricing]
- Price history: 29 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.6 → 4.63  [REVIEW: pricing]; committed {6: 4.09, 12: 3.78, 24: 3.38} → {6: 4.11, 12: 3.81, 24: 3.39}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: on_demand 2.56 → 2.57  [REVIEW: pricing]; committed {6: 2.15, 12: 1.95, 24: 1.74} → {6: 2.16, 12: 1.96, 24: 1.75}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.09 → 5.11  [REVIEW: pricing]; committed {6: 5.09, 12: 5.09, 24: 5.09, 36: 4.06, 48: 3.4, 60: 3.0} → {6: 5.11, 12: 5.11, 24: 5.11, 36: 4.09, 48: 3.42, 60: 3.02}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 11.35, 24: 9.29, 36: 7.23, 48: 5.16, 60: 4.09} → {12: 14.38, 24: 12.32, 36: 9.76, 48: 8.22, 60: 6.67}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.41 → 6.44  [REVIEW: pricing]; committed {1: 5.78, 3: 5.61, 6: 5.5, 12: 5.32} → {1: 5.82, 3: 5.64, 6: 5.53, 12: 5.35}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.32 → 6.35  [REVIEW: pricing]; committed {1: 5.69, 3: 5.52, 6: 5.41, 12: 5.24} → {1: 5.72, 3: 5.55, 6: 5.44, 12: 5.27}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.29 → 6.32  [REVIEW: pricing]; committed {1: 5.66, 3: 5.49, 6: 5.38, 12: 5.21} → {1: 5.69, 3: 5.52, 6: 5.41, 12: 5.24}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: on_demand 3.25 → 3.26  [REVIEW: pricing]; committed {1: 2.62, 3: 2.54, 6: 2.49, 12: 2.41} → {1: 2.64, 3: 2.56, 6: 2.51, 12: 2.43}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.19 → 3.21  [REVIEW: pricing]; committed {1: 2.56, 3: 2.49, 6: 2.44, 12: 2.36} → {1: 2.58, 3: 2.5, 6: 2.45, 12: 2.37}  [REVIEW: pricing]
- Price history: 9 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

## krutrim-cloud

- no changes
- Listed but not a SKU: Spliced (fractional) GPUs: not a whole-GPU shape

## microsoft-azure

- CHANGED `microsoft-azure/IN-PNQ/T4/1x/nc16as-t4-v3`: spot 0.41 → 0.38  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-PNQ/T4/1x/nc4as-t4-v3`: spot 0.18 → 0.16  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-PNQ/T4/1x/nc8as-t4-v3`: spot 0.26 → 0.23  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-PNQ/H100/1x/nc40ads-h100-v5`: spot 5.46 → 4.91  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-PNQ/T4/4x/nc64as-t4-v3`: spot 0.37 → 0.34  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-PNQ/H100/2x/nc80adis-h100-v5`: spot 5.46 → 4.92  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-MAA/T4/1x/nc16as-t4-v3`: spot 0.56 → 0.5  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-MAA/T4/1x/nc4as-t4-v3`: spot 0.24 → 0.22  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-MAA/T4/1x/nc8as-t4-v3`: spot 0.35 → 0.31  [REVIEW: pricing]
- CHANGED `microsoft-azure/IN-MAA/T4/4x/nc64as-t4-v3`: spot 0.5 → 0.45  [REVIEW: pricing]
- Price history: 10 changed observation(s) appended to `data/price-history/microsoft-azure.jsonl`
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
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.5033 (2026-12-01, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 3.01 → 3.0  [REVIEW: pricing]; committed {1: 1.65} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 3.01 → 3.0  [REVIEW: pricing]; committed {1: 1.65} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 3.01 → 3.0  [REVIEW: pricing]; committed {1: 1.65} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.07 → 3.05  [REVIEW: pricing]; committed {1: 2.92} → {1: 2.9}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.07 → 3.05  [REVIEW: pricing]; committed {1: 2.91} → {1: 2.9}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.07 → 3.05  [REVIEW: pricing]; committed {1: 2.91} → {1: 2.9}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.75 → 5.73  [REVIEW: pricing]; committed {1: 5.75} → {1: 5.73}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.75 → 5.73  [REVIEW: pricing]; committed {1: 5.75} → {1: 5.73}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.68 → 1.67  [REVIEW: pricing]; committed {1: 1.68} → {1: 1.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.68 → 1.67  [REVIEW: pricing]; committed {1: 1.68} → {1: 1.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: committed {1: 1.66} → {1: 1.65}  [REVIEW: pricing]
- Price history: 15 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 4.2 → 7.4  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 4.2 → 7.4  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 2.6 → 3.2  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 2.6 → 3.2  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 3.3 → 8.35  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 3.3 → 8.35  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 3.7 → 1.5  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 3.7 → 1.5  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 2.7 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 2.7 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 1.09 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 1.09 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 0.79 → 1.09  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 0.79 → 1.09  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.5 → 3.6  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.5 → 3.6  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.0 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.0 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.38 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.38 → 0.79  [REVIEW: pricing]
- Price history: 20 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B300/1x/30cpu-255gb-268gb`: on_demand 12.53 → 13.18  [REVIEW: pricing]; spot 6.26 → 6.59  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/2x/60cpu-510gb-536gb`: on_demand 12.53 → 13.18  [REVIEW: pricing]; spot 6.26 → 6.59  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/4x/120cpu-1020gb-1072gb`: on_demand 12.53 → 13.18  [REVIEW: pricing]; spot 6.26 → 6.59  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/8x/240cpu-2040gb-2144gb`: on_demand 12.53 → 13.18  [REVIEW: pricing]; spot 6.26 → 6.59  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/1x/30cpu-170gb-180gb`: on_demand 9.6 → 10.09  [REVIEW: pricing]; spot 4.8 → 5.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/2x/60cpu-340gb-360gb`: on_demand 9.61 → 10.09  [REVIEW: pricing]; spot 4.8 → 5.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/4x/120cpu-680gb-720gb`: on_demand 9.6 → 10.09  [REVIEW: pricing]; spot 4.8 → 5.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/8x/240cpu-1360gb-1440gb`: on_demand 9.6 → 10.09  [REVIEW: pricing]; spot 4.8 → 5.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/1x/44cpu-170gb-141gb`: on_demand 6.77 → 7.11  [REVIEW: pricing]; spot 3.38 → 3.56  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/2x/88cpu-340gb-282gb`: on_demand 6.77 → 7.12  [REVIEW: pricing]; spot 3.38 → 3.56  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/4x/176cpu-680gb-564gb`: on_demand 6.77 → 7.11  [REVIEW: pricing]; spot 3.38 → 3.56  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/8x/176cpu-1360gb-1128gb`: on_demand 6.77 → 7.11  [REVIEW: pricing]; spot 3.38 → 3.56  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/30cpu-120gb-80gb`: on_demand 5.29 → 5.51  [REVIEW: pricing]; spot 2.65 → 2.75  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/32cpu-170gb-80gb`: on_demand 5.29 → 5.51  [REVIEW: pricing]; spot 2.65 → 2.75  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/2x/80cpu-340gb-160gb`: on_demand 5.29 → 5.51  [REVIEW: pricing]; spot 2.65 → 2.75  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/4x/176cpu-680gb-320gb`: on_demand 5.29 → 5.51  [REVIEW: pricing]; spot 2.65 → 2.75  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/8x/176cpu-1360gb-640gb`: on_demand 5.29 → 5.51  [REVIEW: pricing]; spot 2.65 → 2.75  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-80gb`: on_demand 2.41 → 2.52  [REVIEW: pricing]; spot 1.21 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.73 → 1.76  [REVIEW: pricing]; spot 0.87 → 0.88  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/2x/44cpu-240gb-160gb`: on_demand 2.41 → 2.52  [REVIEW: pricing]; spot 1.21 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/4x/88cpu-480gb-320gb`: on_demand 2.41 → 2.52  [REVIEW: pricing]; spot 1.21 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-640gb`: on_demand 2.41 → 2.52  [REVIEW: pricing]; spot 1.21 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.73 → 1.76  [REVIEW: pricing]; spot 0.87 → 0.88  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 2.86 → 3.01  [REVIEW: pricing]; spot 1.43 → 1.51  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 2.86 → 3.01  [REVIEW: pricing]; spot 1.43 → 1.51  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 2.87 → 3.01  [REVIEW: pricing]; spot 1.43 → 1.51  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 2.86 → 3.01  [REVIEW: pricing]; spot 1.43 → 1.5  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/1x/10cpu-60gb-48gb`: on_demand 1.62 → 1.71  [REVIEW: pricing]; spot 0.81 → 0.85  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/2x/20cpu-120gb-96gb`: on_demand 1.62 → 1.71  [REVIEW: pricing]; spot 0.81 → 0.85  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/4x/40cpu-240gb-192gb`: on_demand 1.62 → 1.71  [REVIEW: pricing]; spot 0.81 → 0.85  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/8x/80cpu-480gb-384gb`: on_demand 1.62 → 1.71  [REVIEW: pricing]; spot 0.81 → 0.85  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/1x/10cpu-60gb-48gb`: on_demand 0.9 → 0.93  [REVIEW: pricing]; spot 0.45 → 0.47  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/2x/20cpu-120gb-96gb`: on_demand 0.9 → 0.93  [REVIEW: pricing]; spot 0.45 → 0.47  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/4x/40cpu-240gb-192gb`: on_demand 0.9 → 0.93  [REVIEW: pricing]; spot 0.45 → 0.47  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/8x/80cpu-480gb-384gb`: on_demand 0.9 → 0.93  [REVIEW: pricing]; spot 0.45 → 0.47  [REVIEW: pricing]
- Price history: 35 changed observation(s) appended to `data/price-history/verda.jsonl`
- Listed but not a SKU: 1x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 2x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 4x GB300 SXM6 288GB: no accelerator file for this SKU
- Listed but not a SKU: 1x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 2x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 4x Tesla V100 16GB: no accelerator file for this SKU
- Listed but not a SKU: 8x Tesla V100 16GB: no accelerator file for this SKU

## hyperstack

- CHANGED `hyperstack/CA-1/RTX PRO 6000/1x/rtx-pro-6000-se-1x`: on_demand 1.85 → 2.1  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/RTX PRO 6000/2x/rtx-pro-6000-se-2x`: on_demand 1.85 → 2.1  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/RTX PRO 6000/4x/rtx-pro-6000-se-4x`: on_demand 1.85 → 2.1  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/RTX PRO 6000/8x/rtx-pro-6000-se-8x`: on_demand 1.85 → 2.1  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/A100/1x/a100-1x`: on_demand 1.35 → 1.4  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/A100/2x/a100-2x`: on_demand 1.35 → 1.4  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/A100/4x/a100-4x`: on_demand 1.35 → 1.4  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/A100/8x/a100-8x`: on_demand 1.35 → 1.4  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/A100/8x/a100-nvlink-8x`: on_demand 1.4 → 1.45  [REVIEW: pricing]
- CHANGED `hyperstack/US-1/A100/8x/a100-sxm-8x`: on_demand 1.6 → 1.75  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H100/1x/h100-1x`: on_demand 2.5 → 2.7  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H100/2x/h100-2x`: on_demand 2.5 → 2.7  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H100/4x/h100-4x`: on_demand 2.5 → 2.7  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H100/8x/h100-8x`: on_demand 2.5 → 2.7  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H100/8x/h100-nvlink-8x`: on_demand 2.6 → 2.8  [REVIEW: pricing]
- CHANGED `hyperstack/CA-2/H100/8x/h100-sxm-8x`: on_demand 3.2 → 3.84  [REVIEW: pricing]
- CHANGED `hyperstack/US-1/H100/8x/h100-sxm-8x`: on_demand 3.2 → 3.84  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/H200/8x/h200-sxm-8x`: on_demand 3.99 → 5.0  [REVIEW: pricing]
- CHANGED `hyperstack/CA-1/B200/8x/b200-8x`: on_demand 6.0 → 7.0  [REVIEW: pricing]
- Price history: 19 changed observation(s) appended to `data/price-history/hyperstack.jsonl`

## Fetched

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 b6d8e2b82ec6
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 28ff048f0f91
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 39b63a9cd51e
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 1dbad070f1e2
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 50ea57fedc40
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 6a76c1608e98
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 e31c76d97721
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 ae07f3f104fc
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 9aeeaba28c28
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 988d9aadca58
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 aa53af61917a
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1547 B sha1 91e042649d16
- `jl gpus --json` 3240 B sha1 628cb59cb5cd
- `https://jarvislabs.ai/pricing` 157852 B sha1 92aeb6713ce6
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 114784 B sha1 fb7eb2c03383
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114118 B sha1 83f656efc27f
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 113807 B sha1 ee16b8301a6b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 114437 B sha1 9ddda6b7db73
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 114372 B sha1 cdfaaeafd054
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 114051 B sha1 d5886e1ae670
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 113459 B sha1 6e0a139e33cf
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 114481 B sha1 a63a6be6456e
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 114772 B sha1 c90e8978c37c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 113880 B sha1 5e89460ce81e
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 113834 B sha1 1a225d3f87b3
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 114770 B sha1 2caa90a0dd01
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114152 B sha1 cea49af58e30
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 113814 B sha1 dc6f3766df82
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 114456 B sha1 39a3417a3565
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 114400 B sha1 0aced9ea4aa5
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114076 B sha1 3b244d069ec9
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 113475 B sha1 b550774de7cb
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 114487 B sha1 a2e79ff3bad0
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 114794 B sha1 ecc0339c6e8a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 113902 B sha1 83c2f370ead2
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 113833 B sha1 f6924ba83d33
- `https://neysa.ai/pricing/` 331371 B sha1 41871e3dc500
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 131248 B sha1 228c2b86b9a8
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 ed213c8bae6b
- `https://cyfuture.ai/pricing` 523485 B sha1 03ab1c2d818e
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 301300 B sha1 7c3b271b4d22
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 13169 B sha1 a85c4ef5649d
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47037 B sha1 3baf0f9a6a16
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35840 B sha1 2dcf1311661b
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21604 B sha1 eded3f2b6c04
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 199fc022c34a
- `https://nebius.com/prices` 280525 B sha1 8cc768c60654
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3526 B sha1 785639a3fcdd
- `https://api.verda.com/v1/instance-types` 195345 B sha1 0cbf1d2b1342
- `https://www.hyperstack.cloud/gpu-pricing` 148669 B sha1 df92e696ddfd

