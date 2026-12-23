# Pricing refresh 2026-12-23 00:03 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=147, unchanged=292, stale=16, retired=0, failed=0, price_rows=153

## e2e-networks

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.39} → {3: 7.36}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 5.01} → {3: 4.99}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: spot 0.76 → 0.75  [REVIEW: pricing]; committed {3: 3.76} → {3: 3.75}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/RTX PRO 6000/1x/standard`: committed {3: 2.36} → {3: 2.34}  [REVIEW: pricing]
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
- WARNING: unmapped JarvisLabs GPU 'B200'

## acecloud

- no changes
- Listed but not a SKU: RTX 8000 is listed in the AceCloud GPU menu without a plan page or specs; no accelerator file, so not modelled.

## neysa

- no changes

## nxtgen

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: on_demand 3.09 → 3.07  [REVIEW: pricing]; committed {1: 2.47, 6: 2.47, 12: 1.97} → {1: 2.46, 6: 2.46, 12: 1.96}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.08 → 3.07  [REVIEW: pricing]; committed {1: 2.46, 6: 2.46, 12: 1.97} → {1: 2.45, 6: 2.45, 12: 1.96}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: on_demand 2.67 → 2.66  [REVIEW: pricing]; committed {1: 2.14, 6: 2.14, 12: 1.71} → {1: 2.13, 6: 2.13, 12: 1.7}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/L40S/1x/standard`: on_demand 1.59 → 1.58  [REVIEW: pricing]; committed {1: 1.28, 6: 1.28, 12: 1.02} → {1: 1.27, 6: 1.27, 12: 1.01}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/1x/standard`: on_demand 2.72 → 2.7  [REVIEW: pricing]; committed {1: 2.18, 6: 2.18, 12: 1.74} → {1: 2.17, 6: 2.17, 12: 1.74}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.72 → 2.71  [REVIEW: pricing]; committed {1: 2.18, 6: 2.18, 12: 1.74} → {1: 2.17, 6: 2.17, 12: 1.73}  [REVIEW: pricing]
- Price history: 6 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.38 → 4.36  [REVIEW: pricing]
- CHANGED `leapswitch/IN/RTX PRO 6000/1x/standard`: on_demand 1.98 → 1.97  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 5.66, 6: 5.09, 12: 4.88} → {1: 5.63, 6: 5.07, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 5.66, 6: 5.09, 12: 4.88} → {1: 5.63, 6: 5.07, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 5.66, 6: 5.09, 12: 4.88} → {1: 5.63, 6: 5.07, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 5.66, 6: 5.09, 12: 4.88} → {1: 5.63, 6: 5.07, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: on_demand 2.78 → 2.76  [REVIEW: pricing]; committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.61, 6: 2.46, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: on_demand 2.78 → 2.76  [REVIEW: pricing]; committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.61, 6: 2.46, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: on_demand 2.78 → 2.76  [REVIEW: pricing]; committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.61, 6: 2.46, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: on_demand 2.78 → 2.76  [REVIEW: pricing]; committed {1: 2.62, 6: 2.47, 12: 2.31} → {1: 2.61, 6: 2.46, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/1x/standard`: committed {1: 0.8, 6: 0.74, 12: 0.66} → {1: 0.8, 6: 0.73, 12: 0.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/2x/standard`: on_demand 1.33 → 1.32  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/8x/standard`: on_demand 1.3 → 1.29  [REVIEW: pricing]; committed {1: 0.77, 6: 0.69, 12: 0.62} → {1: 0.76, 6: 0.69, 12: 0.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/1x/standard`: on_demand 2.97 → 2.95  [REVIEW: pricing]; committed {1: 2.37, 6: 2.13, 12: 1.78} → {1: 2.36, 6: 2.12, 12: 1.77}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.93 → 2.92  [REVIEW: pricing]; committed {1: 2.32, 6: 2.07, 12: 1.71} → {1: 2.31, 6: 2.06, 12: 1.7}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: on_demand 2.91 → 2.89  [REVIEW: pricing]; committed {1: 2.3, 6: 2.05, 12: 1.69} → {1: 2.29, 6: 2.04, 12: 1.68}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: on_demand 2.88 → 2.86  [REVIEW: pricing]; committed {1: 2.27, 6: 2.02, 12: 1.67} → {1: 2.26, 6: 2.02, 12: 1.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.56 → 3.55  [REVIEW: pricing]; committed {1: 3.2, 6: 2.85, 12: 2.37} → {1: 3.19, 6: 2.83, 12: 2.36}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.52 → 3.51  [REVIEW: pricing]; committed {1: 3.14, 6: 2.76, 12: 2.27} → {1: 3.13, 6: 2.75, 12: 2.26}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: on_demand 3.49 → 3.47  [REVIEW: pricing]; committed {1: 3.11, 6: 2.73, 12: 2.25} → {1: 3.09, 6: 2.72, 12: 2.24}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.45 → 3.44  [REVIEW: pricing]; committed {1: 3.08, 6: 2.7, 12: 2.23} → {1: 3.06, 6: 2.69, 12: 2.22}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/1x/standard`: committed {1: 0.52, 6: 0.47, 12: 0.42} → {1: 0.52, 6: 0.46, 12: 0.42}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/4x/standard`: committed {1: 0.51, 6: 0.45, 12: 0.4} → {1: 0.51, 6: 0.44, 12: 0.39}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/8x/standard`: on_demand 0.57 → 0.56  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: on_demand 2.14 → 2.13  [REVIEW: pricing]; committed {1: 2.12, 6: 2.1, 12: 2.02} → {1: 2.11, 6: 2.09, 12: 2.02}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: on_demand 2.12 → 2.11  [REVIEW: pricing]; committed {1: 2.08, 6: 2.04, 12: 1.94} → {1: 2.07, 6: 2.03, 12: 1.93}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: on_demand 2.1 → 2.09  [REVIEW: pricing]; committed {1: 2.06, 6: 2.01, 12: 1.92} → {1: 2.05, 6: 2.0, 12: 1.92}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: on_demand 2.08 → 2.07  [REVIEW: pricing]; committed {1: 2.04, 6: 1.99, 12: 1.9} → {1: 2.03, 6: 1.98, 12: 1.89}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/1x/standard`: committed {1: 0.88, 6: 0.75, 12: 0.64} → {1: 0.87, 6: 0.74, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/2x/standard`: committed {1: 0.87, 6: 0.73, 12: 0.62} → {1: 0.86, 6: 0.72, 12: 0.61}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/4x/standard`: committed {1: 0.86, 6: 0.72, 12: 0.61} → {1: 0.85, 6: 0.72, 12: 0.61}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/8x/standard`: committed {1: 0.85, 6: 0.71, 12: 0.6} → {1: 0.84, 6: 0.71, 12: 0.6}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: on_demand 3.23 → 3.21  [REVIEW: pricing]; committed {1: 2.35, 6: 1.96, 12: 1.62} → {1: 2.34, 6: 1.95, 12: 1.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.19 → 3.18  [REVIEW: pricing]; committed {1: 2.3, 6: 1.89, 12: 1.56} → {1: 2.29, 6: 1.89, 12: 1.56}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: on_demand 3.16 → 3.14  [REVIEW: pricing]; committed {1: 2.28, 6: 1.88, 12: 1.55} → {1: 2.27, 6: 1.87, 12: 1.54}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/8x/standard`: on_demand 3.13 → 3.11  [REVIEW: pricing]; committed {1: 2.26, 6: 1.86, 12: 1.53} → {1: 2.25, 6: 1.85, 12: 1.52}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 36 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.28 → 5.26  [REVIEW: pricing]; committed {3: 5.14, 6: 4.56, 12: 4.05, 36: 3.84, 48: 3.65} → {3: 5.11, 6: 4.54, 12: 4.03, 36: 3.82, 48: 3.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.75 → 5.72  [REVIEW: pricing]; committed {3: 5.59, 6: 4.96, 12: 4.41, 36: 4.17, 48: 3.97} → {3: 5.56, 6: 4.93, 12: 4.39, 36: 4.16, 48: 3.95}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: on_demand 5.58 → 5.55  [REVIEW: pricing]; committed {3: 5.42, 6: 4.81, 12: 4.28, 36: 4.05, 48: 3.85} → {3: 5.4, 6: 4.79, 12: 4.26, 36: 4.03, 48: 3.83}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: on_demand 3.18 → 3.16  [REVIEW: pricing]; committed {3: 3.09, 6: 2.74, 12: 2.44, 36: 2.31, 48: 2.19} → {3: 3.07, 6: 2.73, 12: 2.42, 36: 2.3, 48: 2.18}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.35 → 4.33  [REVIEW: pricing]; committed {3: 4.23, 6: 3.76, 12: 3.33, 36: 3.16, 48: 3.01} → {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.15, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.72 → 4.7  [REVIEW: pricing]; committed {3: 4.59, 6: 4.07, 12: 3.62, 36: 3.43, 48: 3.26} → {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.88 → 4.86  [REVIEW: pricing]; committed {3: 4.74, 6: 4.21, 12: 3.75, 36: 3.55, 48: 3.37} → {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.36 → 4.34  [REVIEW: pricing]; committed {3: 4.23, 6: 3.76, 12: 3.34, 36: 3.16, 48: 3.0} → {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.15, 48: 2.99}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.72 → 4.7  [REVIEW: pricing]; committed {3: 4.59, 6: 4.07, 12: 3.62, 36: 3.43, 48: 3.26} → {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.88 → 4.86  [REVIEW: pricing]; committed {3: 4.75, 6: 4.21, 12: 3.75, 36: 3.55, 48: 3.37} → {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.14 → 5.12  [REVIEW: pricing]; committed {3: 5.0, 6: 4.44, 12: 3.95, 36: 3.73, 48: 3.55} → {3: 4.98, 6: 4.42, 12: 3.93, 36: 3.72, 48: 3.53}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: on_demand 5.88 → 5.85  [REVIEW: pricing]; committed {3: 5.71, 6: 5.07, 12: 4.5, 36: 4.27, 48: 4.05} → {3: 5.68, 6: 5.04, 12: 4.48, 36: 4.25, 48: 4.04}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.88 → 4.86  [REVIEW: pricing]; committed {3: 4.75, 6: 4.21, 12: 3.75, 36: 3.55, 48: 3.37} → {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: on_demand 2.17 → 2.16  [REVIEW: pricing]; committed {3: 2.1, 6: 1.87, 12: 1.66, 36: 1.57, 48: 1.49} → {3: 2.09, 6: 1.86, 12: 1.65, 36: 1.56, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: on_demand 2.36 → 2.35  [REVIEW: pricing]; committed {3: 2.29, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.62} → {3: 2.28, 6: 2.03, 12: 1.8, 36: 1.7, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: on_demand 2.45 → 2.44  [REVIEW: pricing]; committed {3: 2.37, 6: 2.11, 12: 1.87, 36: 1.78, 48: 1.69} → {3: 2.36, 6: 2.1, 12: 1.86, 36: 1.77, 48: 1.68}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: on_demand 2.52 → 2.51  [REVIEW: pricing]; committed {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.84, 48: 1.74} → {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: on_demand 2.17 → 2.16  [REVIEW: pricing]; committed {3: 2.11, 6: 1.87, 12: 1.66, 36: 1.58, 48: 1.49} → {3: 2.1, 6: 1.86, 12: 1.65, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: on_demand 2.36 → 2.35  [REVIEW: pricing]; committed {3: 2.29, 6: 2.04, 12: 1.81, 36: 1.72, 48: 1.63} → {3: 2.28, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: on_demand 2.53 → 2.52  [REVIEW: pricing]; committed {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.83, 48: 1.74} → {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d8-l4-1x-olu`: committed {3: 0.94, 6: 0.84, 12: 0.75, 36: 0.7, 48: 0.67} → {3: 0.94, 6: 0.84, 12: 0.74, 36: 0.7, 48: 0.67}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: committed {3: 1.02, 6: 0.91, 12: 0.8, 36: 0.76, 48: 0.73} → {3: 1.01, 6: 0.91, 12: 0.8, 36: 0.75, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d16-l4-1x-olu`: on_demand 1.12 → 1.11  [REVIEW: pricing]; committed {3: 1.08, 6: 0.96, 12: 0.86, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: on_demand 1.27 → 1.26  [REVIEW: pricing]; committed {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.88} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: committed {3: 1.02, 6: 0.9, 12: 0.81, 36: 0.76, 48: 0.73} → {3: 1.02, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-d32-l4-2x-olu`: on_demand 1.12 → 1.11  [REVIEW: pricing]; committed {3: 1.08, 6: 0.96, 12: 0.86, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: committed {3: 1.23, 6: 1.1, 12: 0.97, 36: 0.93, 48: 0.88} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.87}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-d48-l4-4x-olu`: committed {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-h48-l4-4x-olu`: committed {3: 1.13, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8} → {3: 1.12, 6: 1.0, 12: 0.89, 36: 0.84, 48: 0.8}  [REVIEW: pricing]
- Price history: 29 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.63 → 4.61  [REVIEW: pricing]; committed {6: 4.11, 12: 3.81, 24: 3.4} → {6: 4.1, 12: 3.79, 24: 3.38}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: on_demand 2.58 → 2.56  [REVIEW: pricing]; committed {6: 2.17, 12: 1.96, 24: 1.75} → {6: 2.16, 12: 1.95, 24: 1.75}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.12 → 5.1  [REVIEW: pricing]; committed {6: 5.12, 12: 5.12, 24: 5.12, 36: 4.09, 48: 3.42, 60: 3.02} → {6: 5.1, 12: 5.1, 24: 5.1, 36: 4.07, 48: 3.41, 60: 3.01}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.4, 24: 12.34, 36: 9.78, 48: 8.23, 60: 6.68} → {12: 14.33, 24: 12.29, 36: 9.73, 48: 8.19, 60: 6.65}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.45 → 6.42  [REVIEW: pricing]; committed {1: 5.82, 3: 5.65, 6: 5.53, 12: 5.36} → {1: 5.8, 3: 5.62, 6: 5.51, 12: 5.33}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.36 → 6.33  [REVIEW: pricing]; committed {1: 5.73, 3: 5.56, 6: 5.45, 12: 5.27} → {1: 5.71, 3: 5.54, 6: 5.42, 12: 5.25}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.33 → 6.3  [REVIEW: pricing]; committed {1: 5.7, 3: 5.53, 6: 5.42, 12: 5.25} → {1: 5.68, 3: 5.51, 6: 5.39, 12: 5.22}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: on_demand 3.27 → 3.25  [REVIEW: pricing]; committed {1: 2.64, 3: 2.56, 6: 2.51, 12: 2.43} → {1: 2.63, 3: 2.55, 6: 2.5, 12: 2.42}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.21 → 3.2  [REVIEW: pricing]; committed {1: 2.58, 3: 2.5, 6: 2.45, 12: 2.38} → {1: 2.57, 3: 2.49, 6: 2.44, 12: 2.36}  [REVIEW: pricing]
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
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.7947 (2026-12-22, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.0 → 2.99  [REVIEW: pricing]; committed {1: 2.85} → {1: 2.84}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.0 → 2.99  [REVIEW: pricing]; committed {1: 2.85} → {1: 2.84}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.0 → 2.99  [REVIEW: pricing]; committed {1: 2.85} → {1: 2.84}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.62 → 5.61  [REVIEW: pricing]; committed {1: 5.62} → {1: 5.61}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.62 → 5.61  [REVIEW: pricing]; committed {1: 5.62} → {1: 5.61}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: on_demand 1.62 → 1.61  [REVIEW: pricing]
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

- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 9.49 → 10.09  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 9.49 → 10.09  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 7.88 → 7.5  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 7.88 → 7.5  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 5.3 → 5.5  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 5.3 → 5.5  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 3.0 → 2.76  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 3.0 → 2.76  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 3.23 → 2.52  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 3.23 → 2.52  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 2.31 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 2.31 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.96 → 3.25  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.96 → 3.25  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.71 → 1.6  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.71 → 1.6  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.68 → 1.12  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.68 → 1.12  [REVIEW: pricing]
- Price history: 18 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B300/1x/30cpu-255gb-268gb`: on_demand 13.85 → 15.15  [REVIEW: pricing]; spot 6.92 → 6.06  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/2x/60cpu-510gb-536gb`: on_demand 13.85 → 15.15  [REVIEW: pricing]; spot 6.92 → 6.06  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/4x/120cpu-1020gb-1072gb`: on_demand 13.85 → 15.15  [REVIEW: pricing]; spot 6.92 → 6.06  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/8x/240cpu-2040gb-2144gb`: on_demand 13.85 → 15.15  [REVIEW: pricing]; spot 6.92 → 6.06  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/1x/30cpu-170gb-180gb`: on_demand 10.44 → 10.1  [REVIEW: pricing]; spot 5.22 → 4.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/2x/60cpu-340gb-360gb`: on_demand 10.44 → 10.1  [REVIEW: pricing]; spot 5.22 → 4.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/4x/120cpu-680gb-720gb`: on_demand 10.44 → 10.1  [REVIEW: pricing]; spot 5.22 → 4.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/8x/240cpu-1360gb-1440gb`: on_demand 10.44 → 10.1  [REVIEW: pricing]; spot 5.22 → 4.04  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/1x/44cpu-170gb-141gb`: on_demand 7.4 → 7.98  [REVIEW: pricing]; spot 3.7 → 3.19  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/2x/88cpu-340gb-282gb`: on_demand 7.4 → 7.97  [REVIEW: pricing]; spot 3.7 → 3.19  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/4x/176cpu-680gb-564gb`: on_demand 7.4 → 7.97  [REVIEW: pricing]; spot 3.7 → 3.19  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/8x/176cpu-1360gb-1128gb`: on_demand 7.4 → 7.98  [REVIEW: pricing]; spot 3.7 → 3.19  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/30cpu-120gb-80gb`: on_demand 5.62 → 5.67  [REVIEW: pricing]; spot 2.81 → 2.27  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/32cpu-170gb-80gb`: on_demand 5.62 → 5.67  [REVIEW: pricing]; spot 2.81 → 2.27  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/2x/80cpu-340gb-160gb`: on_demand 5.62 → 5.67  [REVIEW: pricing]; spot 2.81 → 2.27  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/4x/176cpu-680gb-320gb`: on_demand 5.62 → 5.67  [REVIEW: pricing]; spot 2.81 → 2.27  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/8x/176cpu-1360gb-640gb`: on_demand 5.62 → 5.67  [REVIEW: pricing]; spot 2.81 → 2.27  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-80gb`: on_demand 2.58 → 2.15  [REVIEW: pricing]; spot 1.29 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.73 → 1.59  [REVIEW: pricing]; spot 0.87 → 0.64  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/2x/44cpu-240gb-160gb`: on_demand 2.58 → 2.15  [REVIEW: pricing]; spot 1.29 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/4x/88cpu-480gb-320gb`: on_demand 2.58 → 2.15  [REVIEW: pricing]; spot 1.29 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-640gb`: on_demand 2.58 → 2.15  [REVIEW: pricing]; spot 1.29 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.73 → 1.59  [REVIEW: pricing]; spot 0.87 → 0.64  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 3.15 → 3.24  [REVIEW: pricing]; spot 1.57 → 1.3  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 3.15 → 3.24  [REVIEW: pricing]; spot 1.57 → 1.3  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 3.15 → 3.24  [REVIEW: pricing]; spot 1.57 → 1.3  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 3.15 → 3.24  [REVIEW: pricing]; spot 1.57 → 1.3  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/1x/20cpu-60gb-48gb`: on_demand 1.96 → 1.55  [REVIEW: pricing]; spot 0.98 → 0.62  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/2x/40cpu-120gb-96gb`: on_demand 1.96 → 1.55  [REVIEW: pricing]; spot 0.98 → 0.62  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/4x/80cpu-240gb-192gb`: on_demand 1.96 → 1.55  [REVIEW: pricing]; spot 0.98 → 0.62  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/8x/160cpu-480gb-384gb`: on_demand 1.96 → 1.55  [REVIEW: pricing]; spot 0.98 → 0.62  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/1x/10cpu-60gb-48gb`: on_demand 1.72 → 1.76  [REVIEW: pricing]; spot 0.86 → 0.69  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/2x/20cpu-120gb-96gb`: on_demand 1.72 → 1.76  [REVIEW: pricing]; spot 0.86 → 0.69  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/4x/40cpu-240gb-192gb`: on_demand 1.72 → 1.76  [REVIEW: pricing]; spot 0.86 → 0.69  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/8x/80cpu-480gb-384gb`: on_demand 1.72 → 1.76  [REVIEW: pricing]; spot 0.86 → 0.69  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/1x/10cpu-60gb-48gb`: on_demand 0.95 → 0.96  [REVIEW: pricing]; spot 0.48 → 0.39  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/2x/20cpu-120gb-96gb`: on_demand 0.95 → 0.96  [REVIEW: pricing]; spot 0.48 → 0.39  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/4x/40cpu-240gb-192gb`: on_demand 0.95 → 0.96  [REVIEW: pricing]; spot 0.48 → 0.39  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/8x/80cpu-480gb-384gb`: on_demand 0.95 → 0.96  [REVIEW: pricing]; spot 0.48 → 0.39  [REVIEW: pricing]
- Price history: 39 changed observation(s) appended to `data/price-history/verda.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 1d6008777372
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 bb35f143c21f
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 e167681d981c
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 de3eab243abe
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 37d1eb050154
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 344d184a4023
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 9752390e308b
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 e44626d903f0
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 fa80d6837c5c
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 d2e034467f1c
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 2ec207410cc0
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 2877ca1f32ef
- `jl gpus --json` 3556 B sha1 3e57fbdff6d8
- `https://jarvislabs.ai/pricing` 182215 B sha1 52f0263ebf79
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 116160 B sha1 7d4fabbb81e0
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 115494 B sha1 a5ecd6b04765
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 115183 B sha1 c1612bec5215
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 115803 B sha1 e0066f64b17d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 115748 B sha1 9585087c082c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 115427 B sha1 20e3a017745f
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 114835 B sha1 71a3a305aa6c
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 115857 B sha1 997f2d1d7271
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 116148 B sha1 dddc99ef54c0
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 115256 B sha1 184110e48389
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 115210 B sha1 22096364bc48
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 116146 B sha1 5e54d3829488
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 115528 B sha1 71e6f5493fb4
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 115190 B sha1 8debc441b430
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115832 B sha1 f870f6467325
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115776 B sha1 48514935ddb3
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 115452 B sha1 011298d42b87
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114851 B sha1 1888ca9e8d7b
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115863 B sha1 18d9104c5c35
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 116170 B sha1 37ecc065a85a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 115278 B sha1 e740a2d28744
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 115209 B sha1 2f4a76227052
- `https://neysa.ai/pricing/` 332213 B sha1 d0ce439b193f
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 118013 B sha1 7f3fc02452d6
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 7896d6d0b651
- `https://cyfuture.ai/pricing` 527214 B sha1 c8f59d8b8499
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47030 B sha1 82403b0f2ee4
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 37867 B sha1 1a9b7c7ae860
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21451 B sha1 30f04724a0bc
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 8138162 B sha1 128685c0b858
- `https://nebius.com/prices` 288864 B sha1 dbef66fba9d6
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3547 B sha1 5c7b9f401c57
- `https://api.verda.com/v1/instance-types` 213883 B sha1 4fc226a56eee
- `https://www.hyperstack.cloud/gpu-pricing` 340422 B sha1 25ad000e5321

