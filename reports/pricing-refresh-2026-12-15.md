# Pricing refresh 2026-12-15 00:06 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=119, unchanged=320, stale=16, retired=0, failed=0, price_rows=117

## e2e-networks

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.39} → {3: 7.41}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 5.01} → {3: 5.02}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: committed {3: 3.76} → {3: 3.77}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/RTX PRO 6000/1x/standard`: committed {3: 2.35} → {3: 2.36}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/A100/1x/standard`: spot 0.71 → 0.72  [REVIEW: pricing]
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

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: on_demand 3.08 → 3.09  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.08 → 3.09  [REVIEW: pricing]; committed {1: 2.46, 6: 2.46, 12: 1.97} → {1: 2.47, 6: 2.47, 12: 1.98}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: on_demand 2.67 → 2.68  [REVIEW: pricing]; committed {1: 2.14, 6: 2.14, 12: 1.71} → {1: 2.15, 6: 2.15, 12: 1.71}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/1x/standard`: committed {1: 2.17, 6: 2.17, 12: 1.74} → {1: 2.18, 6: 2.18, 12: 1.75}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.72 → 2.73  [REVIEW: pricing]; committed {1: 2.17, 6: 2.17, 12: 1.74} → {1: 2.18, 6: 2.18, 12: 1.74}  [REVIEW: pricing]
- Price history: 4 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.38 → 4.39  [REVIEW: pricing]
- CHANGED `leapswitch/IN/RTX PRO 6000/1x/standard`: on_demand 1.98 → 1.99  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.22, 6: 7.71, 12: 6.17} → {1: 8.24, 6: 7.73, 12: 6.18}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.22, 6: 7.71, 12: 6.17} → {1: 8.24, 6: 7.73, 12: 6.18}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.17, 6: 5.78, 12: 4.63} → {1: 6.18, 6: 5.8, 12: 4.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.11, 6: 3.85, 12: 3.08} → {1: 4.12, 6: 3.86, 12: 3.09}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.63, 6: 2.47, 12: 2.32}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.63, 6: 2.47, 12: 2.32}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.63, 6: 2.47, 12: 2.32}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.63, 6: 2.47, 12: 2.32}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/2x/standard`: committed {1: 0.78, 6: 0.71, 12: 0.64} → {1: 0.79, 6: 0.71, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/4x/standard`: on_demand 1.31 → 1.32  [REVIEW: pricing]; committed {1: 0.77, 6: 0.7, 12: 0.63} → {1: 0.78, 6: 0.7, 12: 0.63}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/8x/standard`: committed {1: 0.77, 6: 0.69, 12: 0.62} → {1: 0.77, 6: 0.7, 12: 0.63}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/1x/standard`: on_demand 2.96 → 2.97  [REVIEW: pricing]; committed {1: 2.37, 6: 2.13, 12: 1.77} → {1: 2.38, 6: 2.14, 12: 1.78}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.93 → 2.94  [REVIEW: pricing]; committed {1: 2.32, 6: 2.07, 12: 1.7} → {1: 2.33, 6: 2.07, 12: 1.71}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: committed {1: 2.3, 6: 2.04, 12: 1.69} → {1: 2.3, 6: 2.05, 12: 1.69}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: on_demand 2.87 → 2.88  [REVIEW: pricing]; committed {1: 2.27, 6: 2.02, 12: 1.67} → {1: 2.28, 6: 2.03, 12: 1.67}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.56 → 3.57  [REVIEW: pricing]; committed {1: 3.2, 6: 2.85, 12: 2.37} → {1: 3.21, 6: 2.85, 12: 2.38}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.52 → 3.53  [REVIEW: pricing]; committed {1: 3.14, 6: 2.76, 12: 2.27} → {1: 3.15, 6: 2.77, 12: 2.28}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: on_demand 3.49 → 3.5  [REVIEW: pricing]; committed {1: 3.11, 6: 2.73, 12: 2.25} → {1: 3.11, 6: 2.74, 12: 2.26}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.45 → 3.46  [REVIEW: pricing]; committed {1: 3.07, 6: 2.7, 12: 2.23} → {1: 3.08, 6: 2.71, 12: 2.23}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/1x/standard`: on_demand 0.58 → 0.59  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/2x/standard`: committed {1: 0.51, 6: 0.45, 12: 0.4} → {1: 0.52, 6: 0.45, 12: 0.4}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/4x/standard`: committed {1: 0.51, 6: 0.45, 12: 0.39} → {1: 0.51, 6: 0.45, 12: 0.4}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: on_demand 2.14 → 2.15  [REVIEW: pricing]; committed {1: 2.12, 6: 2.1, 12: 2.02} → {1: 2.13, 6: 2.1, 12: 2.03}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: on_demand 2.12 → 2.13  [REVIEW: pricing]; committed {1: 2.08, 6: 2.03, 12: 1.94} → {1: 2.08, 6: 2.04, 12: 1.95}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: committed {1: 2.06, 6: 2.01, 12: 1.92} → {1: 2.06, 6: 2.01, 12: 1.93}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: committed {1: 2.03, 6: 1.99, 12: 1.9} → {1: 2.04, 6: 1.99, 12: 1.91}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/1x/standard`: on_demand 1.09 → 1.1  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/2x/standard`: committed {1: 0.87, 6: 0.72, 12: 0.62} → {1: 0.87, 6: 0.73, 12: 0.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/4x/standard`: on_demand 1.07 → 1.08  [REVIEW: pricing]; committed {1: 0.85, 6: 0.72, 12: 0.61} → {1: 0.86, 6: 0.72, 12: 0.61}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/8x/standard`: committed {1: 0.85, 6: 0.71, 12: 0.6} → {1: 0.85, 6: 0.71, 12: 0.61}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: on_demand 3.22 → 3.23  [REVIEW: pricing]; committed {1: 2.35, 6: 1.96, 12: 1.62} → {1: 2.35, 6: 1.96, 12: 1.63}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.19 → 3.2  [REVIEW: pricing]; committed {1: 2.3, 6: 1.89, 12: 1.56} → {1: 2.3, 6: 1.9, 12: 1.57}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: committed {1: 2.28, 6: 1.87, 12: 1.55} → {1: 2.28, 6: 1.88, 12: 1.55}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/8x/standard`: committed {1: 2.25, 6: 1.86, 12: 1.53} → {1: 2.26, 6: 1.86, 12: 1.53}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 33 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.28 → 5.29  [REVIEW: pricing]; committed {3: 5.13, 6: 4.56, 12: 4.05, 36: 3.84, 48: 3.64} → {3: 5.15, 6: 4.57, 12: 4.06, 36: 3.85, 48: 3.65}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.74 → 5.76  [REVIEW: pricing]; committed {3: 5.58, 6: 4.95, 12: 4.4, 36: 4.17, 48: 3.96} → {3: 5.6, 6: 4.97, 12: 4.41, 36: 4.18, 48: 3.97}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: on_demand 5.57 → 5.59  [REVIEW: pricing]; committed {3: 5.42, 6: 4.81, 12: 4.27, 36: 4.05, 48: 3.85} → {3: 5.43, 6: 4.82, 12: 4.28, 36: 4.06, 48: 3.86}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: committed {3: 3.09, 6: 2.74, 12: 2.43, 36: 2.31, 48: 2.19} → {3: 3.09, 6: 2.74, 12: 2.44, 36: 2.31, 48: 2.2}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.35 → 4.36  [REVIEW: pricing]; committed {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.01} → {3: 4.24, 6: 3.76, 12: 3.34, 36: 3.17, 48: 3.02}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.72 → 4.73  [REVIEW: pricing]; committed {3: 4.59, 6: 4.07, 12: 3.61, 36: 3.43, 48: 3.26} → {3: 4.6, 6: 4.08, 12: 3.62, 36: 3.44, 48: 3.26}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.88 → 4.89  [REVIEW: pricing]; committed {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.55, 48: 3.36} → {3: 4.75, 6: 4.22, 12: 3.75, 36: 3.56, 48: 3.37}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.35 → 4.37  [REVIEW: pricing]; committed {3: 4.23, 6: 3.75, 12: 3.34, 36: 3.16, 48: 3.0} → {3: 4.24, 6: 3.76, 12: 3.35, 36: 3.17, 48: 3.01}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.72 → 4.73  [REVIEW: pricing]; committed {3: 4.59, 6: 4.07, 12: 3.62, 36: 3.43, 48: 3.26} → {3: 4.6, 6: 4.08, 12: 3.63, 36: 3.44, 48: 3.26}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.88 → 4.89  [REVIEW: pricing]; committed {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.54, 48: 3.37} → {3: 4.76, 6: 4.22, 12: 3.75, 36: 3.55, 48: 3.38}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.14 → 5.15  [REVIEW: pricing]; committed {3: 5.0, 6: 4.44, 12: 3.94, 36: 3.73, 48: 3.55} → {3: 5.01, 6: 4.45, 12: 3.95, 36: 3.74, 48: 3.56}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: on_demand 5.88 → 5.89  [REVIEW: pricing]; committed {3: 5.71, 6: 5.06, 12: 4.5, 36: 4.27, 48: 4.05} → {3: 5.72, 6: 5.08, 12: 4.51, 36: 4.28, 48: 4.06}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.88 → 4.89  [REVIEW: pricing]; committed {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.55, 48: 3.37} → {3: 4.76, 6: 4.22, 12: 3.75, 36: 3.56, 48: 3.38}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: on_demand 2.16 → 2.17  [REVIEW: pricing]; committed {3: 2.1, 6: 1.87, 12: 1.66, 36: 1.57, 48: 1.49} → {3: 2.1, 6: 1.88, 12: 1.66, 36: 1.57, 48: 1.5}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.62} → {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: committed {3: 2.37, 6: 2.11, 12: 1.87, 36: 1.77, 48: 1.69} → {3: 2.38, 6: 2.12, 12: 1.88, 36: 1.78, 48: 1.69}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: on_demand 2.52 → 2.53  [REVIEW: pricing]; committed {3: 2.46, 6: 2.17, 12: 1.94, 36: 1.84, 48: 1.74} → {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.84, 48: 1.75}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: on_demand 2.16 → 2.17  [REVIEW: pricing]; committed {3: 2.1, 6: 1.87, 12: 1.66, 36: 1.57, 48: 1.49} → {3: 2.11, 6: 1.87, 12: 1.66, 36: 1.58, 48: 1.5}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: committed {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.63} → {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.72, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.83, 48: 1.74} → {3: 2.46, 6: 2.19, 12: 1.94, 36: 1.84, 48: 1.75}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d8-l4-1x-olu`: on_demand 0.97 → 0.98  [REVIEW: pricing]; committed {3: 0.94, 6: 0.84, 12: 0.75, 36: 0.7, 48: 0.67} → {3: 0.94, 6: 0.85, 12: 0.75, 36: 0.71, 48: 0.67}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: committed {3: 1.02, 6: 0.91, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.02, 6: 0.91, 12: 0.8, 36: 0.76, 48: 0.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d16-l4-1x-olu`: on_demand 1.11 → 1.12  [REVIEW: pricing]; committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.97, 12: 0.86, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.88} → {3: 1.24, 6: 1.1, 12: 0.98, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: committed {3: 1.02, 6: 0.9, 12: 0.81, 36: 0.76, 48: 0.72} → {3: 1.03, 6: 0.91, 12: 0.81, 36: 0.76, 48: 0.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-d32-l4-2x-olu`: on_demand 1.11 → 1.12  [REVIEW: pricing]; committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.97, 12: 0.86, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: committed {3: 1.23, 6: 1.1, 12: 0.97, 36: 0.93, 48: 0.88} → {3: 1.24, 6: 1.1, 12: 0.98, 36: 0.93, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-d48-l4-4x-olu`: on_demand 1.04 → 1.05  [REVIEW: pricing]; committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.02, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- Price history: 29 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.63 → 4.64  [REVIEW: pricing]; committed {6: 4.11, 12: 3.81, 24: 3.4} → {6: 4.12, 12: 3.82, 24: 3.41}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: committed {6: 2.16, 12: 1.96, 24: 1.75} → {6: 2.17, 12: 1.96, 24: 1.76}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.12 → 5.13  [REVIEW: pricing]; committed {6: 5.12, 12: 5.12, 24: 5.12, 36: 4.09, 48: 3.42, 60: 3.02} → {6: 5.13, 12: 5.13, 24: 5.13, 36: 4.1, 48: 3.43, 60: 3.03}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.39, 24: 12.33, 36: 9.77, 48: 8.22, 60: 6.68} → {12: 14.43, 24: 12.37, 36: 9.79, 48: 8.24, 60: 6.69}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.45 → 6.46  [REVIEW: pricing]; committed {1: 5.82, 3: 5.65, 6: 5.53, 12: 5.36} → {1: 5.84, 3: 5.66, 6: 5.54, 12: 5.37}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.36 → 6.37  [REVIEW: pricing]; committed {1: 5.73, 3: 5.56, 6: 5.44, 12: 5.27} → {1: 5.74, 3: 5.57, 6: 5.46, 12: 5.28}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.33 → 6.35  [REVIEW: pricing]; committed {1: 5.7, 3: 5.53, 6: 5.41, 12: 5.24} → {1: 5.71, 3: 5.54, 6: 5.43, 12: 5.26}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: on_demand 3.27 → 3.28  [REVIEW: pricing]; committed {1: 2.64, 3: 2.56, 6: 2.51, 12: 2.43} → {1: 2.65, 3: 2.57, 6: 2.51, 12: 2.43}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.21 → 3.22  [REVIEW: pricing]; committed {1: 2.58, 3: 2.5, 6: 2.45, 12: 2.37} → {1: 2.59, 3: 2.51, 6: 2.46, 12: 2.38}  [REVIEW: pricing]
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
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.1936 (2026-12-14, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.98 → 2.96  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.62}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.98 → 2.96  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.62}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.98 → 2.96  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.62}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.03 → 3.01  [REVIEW: pricing]; committed {1: 2.88} → {1: 2.86}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.03 → 3.01  [REVIEW: pricing]; committed {1: 2.88} → {1: 2.86}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.03 → 3.01  [REVIEW: pricing]; committed {1: 2.88} → {1: 2.86}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.68 → 5.65  [REVIEW: pricing]; committed {1: 5.68} → {1: 5.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.68 → 5.65  [REVIEW: pricing]; committed {1: 5.68} → {1: 5.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.66 → 1.65  [REVIEW: pricing]; committed {1: 1.66} → {1: 1.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.66 → 1.65  [REVIEW: pricing]; committed {1: 1.66} → {1: 1.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: on_demand 1.63 → 1.62  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/2x/l40s-180`: committed {1: 1.49} → {1: 1.48}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/4x/l40s-360`: committed {1: 1.49} → {1: 1.48}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/1x/l40s-90`: committed {1: 1.49} → {1: 1.48}  [REVIEW: pricing]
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 6.52 → 7.27  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 6.52 → 7.27  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 6.98 → 7.09  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 6.98 → 7.09  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 7.71 → 6.64  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 7.71 → 6.64  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 3.45 → 3.61  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 3.45 → 3.61  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 4.6 → 5.01  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 4.6 → 5.01  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 2.41 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 2.41 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 1.57 → 2.31  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 1.57 → 2.31  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 1.5 → 2.41  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 1.5 → 2.41  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 0.95 → 2.3  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 0.95 → 2.3  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.13 → 2.32  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.13 → 2.32  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.3 → 4.79  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.3 → 4.79  [REVIEW: pricing]
- Price history: 22 changed observation(s) appended to `data/price-history/nebius.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 580163e22698
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 68b68ccf59a2
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 f82376227ea2
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 f403f044c033
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 acf8a31aba32
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 d0c03e7e8a15
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 26433f992942
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 824bf38c8a49
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 932514ed3980
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 bd60bf13ab73
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 b7aef4d8cbfb
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 32293294d2d0
- `jl gpus --json` 3560 B sha1 0380a64495d1
- `https://jarvislabs.ai/pricing` 166809 B sha1 c7b1743bf4a4
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 115509 B sha1 f021bc58a2d9
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114843 B sha1 c53f23fee43b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 114532 B sha1 f9739e38c861
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 115162 B sha1 3806ff0aa9b0
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 115097 B sha1 64e466f07424
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 114776 B sha1 d5ebe9a8e997
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 114184 B sha1 1f7ebbd894f6
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 115206 B sha1 faea6f332eef
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 115497 B sha1 ad665066f557
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 114605 B sha1 a5ca59e1dbc6
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 114559 B sha1 1a9bd50bee66
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 115495 B sha1 9d33344a7ab1
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114877 B sha1 7ac4f332cf04
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 114539 B sha1 aaea41ab105a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115181 B sha1 190e10fc3f3d
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115125 B sha1 b6b93947627f
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114801 B sha1 f0b0b5569883
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114200 B sha1 57f83bdf7bd0
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115212 B sha1 9fe0eb5d70cc
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 115519 B sha1 407e30f37d8d
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 114627 B sha1 068fabb98c9d
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 114558 B sha1 a1f1341dd7b4
- `https://neysa.ai/pricing/` 352041 B sha1 e303cf2baef6
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 120761 B sha1 6223ecf09ecb
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 a223d95f0bed
- `https://cyfuture.ai/pricing` 527199 B sha1 6abb336672b9
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47035 B sha1 01a910e871b4
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35904 B sha1 3487e803c2e2
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21594 B sha1 88aa6b982cf5
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 e014217ba121
- `https://nebius.com/prices` 286583 B sha1 92d5bf9b8dda
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3541 B sha1 a94978a9834a
- `https://api.verda.com/v1/instance-types` 213871 B sha1 6d51b4768440
- `https://www.hyperstack.cloud/gpu-pricing` 235628 B sha1 c16985eab32f

