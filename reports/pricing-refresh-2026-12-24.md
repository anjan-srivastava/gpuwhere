# Pricing refresh 2026-12-24 00:04 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=88, unchanged=351, stale=16, retired=0, failed=0, price_rows=104

## e2e-networks

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/H200/1x/standard`: committed {3: 4.99} → {3: 4.98}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: committed {3: 3.75} → {3: 3.74}  [REVIEW: pricing]
- STALE `skus/e2e-networks/IN-DEL/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/e2e-networks/IN-DEL/H200/4x/standard.json` — no current source covers H200 4x; left for human review
- Price history: 2 changed observation(s) appended to `data/price-history/e2e-networks.jsonl`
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

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.07 → 3.06  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/1x/standard`: committed {1: 2.17, 6: 2.17, 12: 1.74} → {1: 2.16, 6: 2.16, 12: 1.73}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: committed {1: 2.17, 6: 2.17, 12: 1.73} → {1: 2.16, 6: 2.16, 12: 1.73}  [REVIEW: pricing]
- Price history: 3 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 5.63, 6: 5.07, 12: 4.86} → {1: 5.63, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 5.63, 6: 5.07, 12: 4.86} → {1: 5.63, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 5.63, 6: 5.07, 12: 4.86} → {1: 5.63, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: committed {1: 2.26, 6: 2.02, 12: 1.66} → {1: 2.26, 6: 2.01, 12: 1.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: on_demand 3.55 → 3.54  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: committed {1: 3.13, 6: 2.75, 12: 2.26} → {1: 3.12, 6: 2.75, 12: 2.26}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: committed {1: 2.11, 6: 2.09, 12: 2.02} → {1: 2.11, 6: 2.09, 12: 2.01}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: committed {1: 2.07, 6: 2.03, 12: 1.93} → {1: 2.07, 6: 2.02, 12: 1.93}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: committed {1: 2.05, 6: 2.0, 12: 1.92} → {1: 2.05, 6: 2.0, 12: 1.91}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: committed {1: 2.03, 6: 1.98, 12: 1.89} → {1: 2.02, 6: 1.98, 12: 1.89}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: committed {1: 2.29, 6: 1.89, 12: 1.56} → {1: 2.29, 6: 1.88, 12: 1.56}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/8x/standard`: committed {1: 2.25, 6: 1.85, 12: 1.52} → {1: 2.24, 6: 1.85, 12: 1.52}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 23 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: committed {3: 5.11, 6: 4.54, 12: 4.03, 36: 3.82, 48: 3.63} → {3: 5.11, 6: 4.53, 12: 4.03, 36: 3.82, 48: 3.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: committed {3: 5.56, 6: 4.93, 12: 4.39, 36: 4.16, 48: 3.95} → {3: 5.56, 6: 4.93, 12: 4.38, 36: 4.15, 48: 3.95}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: committed {3: 5.4, 6: 4.79, 12: 4.26, 36: 4.03, 48: 3.83} → {3: 5.39, 6: 4.79, 12: 4.25, 36: 4.03, 48: 3.83}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: committed {3: 3.07, 6: 2.73, 12: 2.42, 36: 2.3, 48: 2.18} → {3: 3.07, 6: 2.72, 12: 2.42, 36: 2.3, 48: 2.18}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: committed {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.15, 48: 3.0} → {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.14, 48: 2.99}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: committed {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.24} → {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: on_demand 4.34 → 4.33  [REVIEW: pricing]; committed {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.15, 48: 2.99} → {3: 4.21, 6: 3.74, 12: 3.32, 36: 3.14, 48: 2.99}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: committed {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.42, 48: 3.24} → {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: committed {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.36} → {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: committed {3: 5.68, 6: 5.04, 12: 4.48, 36: 4.25, 48: 4.04} → {3: 5.68, 6: 5.04, 12: 4.48, 36: 4.25, 48: 4.03}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: committed {3: 4.73, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35} → {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: on_demand 2.16 → 2.15  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.28, 6: 2.03, 12: 1.8, 36: 1.7, 48: 1.62} → {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-e24-l40s-1x-olu`: on_demand 2.44 → 2.43  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: committed {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74} → {3: 2.44, 6: 2.16, 12: 1.93, 36: 1.83, 48: 1.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: on_demand 2.16 → 2.15  [REVIEW: pricing]; committed {3: 2.1, 6: 1.86, 12: 1.65, 36: 1.57, 48: 1.49} → {3: 2.09, 6: 1.86, 12: 1.65, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: committed {3: 2.28, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62} → {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: on_demand 2.52 → 2.51  [REVIEW: pricing]; committed {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.74} → {3: 2.44, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h8-l4-1x-olu`: on_demand 1.05 → 1.04  [REVIEW: pricing]; committed {3: 1.01, 6: 0.91, 12: 0.8, 36: 0.75, 48: 0.72} → {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.75, 48: 0.72}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d16-l4-1x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h16-l4-2x-olu`: on_demand 1.05 → 1.04  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-d32-l4-2x-olu`: committed {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.77} → {3: 1.08, 6: 0.96, 12: 0.85, 36: 0.81, 48: 0.76}  [REVIEW: pricing]
- Price history: 24 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: committed {6: 4.1, 12: 3.79, 24: 3.38} → {6: 4.09, 12: 3.79, 24: 3.38}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: committed {6: 2.16, 12: 1.95, 24: 1.75} → {6: 2.15, 12: 1.95, 24: 1.74}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: on_demand 5.1 → 5.09  [REVIEW: pricing]; committed {6: 5.1, 12: 5.1, 24: 5.1, 36: 4.07, 48: 3.41, 60: 3.01} → {6: 5.09, 12: 5.09, 24: 5.09, 36: 4.07, 48: 3.4, 60: 3.0}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.33, 24: 12.29, 36: 9.73, 48: 8.19, 60: 6.65} → {12: 14.32, 24: 12.28, 36: 9.73, 48: 8.19, 60: 6.65}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: committed {1: 5.8, 3: 5.62, 6: 5.51, 12: 5.33} → {1: 5.79, 3: 5.62, 6: 5.5, 12: 5.33}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: committed {1: 5.71, 3: 5.54, 6: 5.42, 12: 5.25} → {1: 5.7, 3: 5.53, 6: 5.42, 12: 5.25}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: committed {1: 5.68, 3: 5.51, 6: 5.39, 12: 5.22} → {1: 5.67, 3: 5.5, 6: 5.39, 12: 5.22}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.2 → 3.19  [REVIEW: pricing]
- Price history: 8 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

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
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.8498 (2026-12-23, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.64 → 1.63  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.64 → 1.63  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/2x/l40s-180`: on_demand 1.5 → 1.49  [REVIEW: pricing]; committed {1: 1.48} → {1: 1.47}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/4x/l40s-360`: on_demand 1.5 → 1.49  [REVIEW: pricing]; committed {1: 1.48} → {1: 1.47}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/1x/l40s-90`: on_demand 1.5 → 1.49  [REVIEW: pricing]; committed {1: 1.48} → {1: 1.47}  [REVIEW: pricing]
- Price history: 8 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 7.0 → 9.49  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 7.0 → 9.49  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 10.09 → 16.39  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 10.09 → 16.39  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 7.5 → 7.38  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 7.5 → 7.38  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 5.0 → 5.5  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 5.0 → 5.5  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 5.5 → 6.5  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 5.5 → 6.5  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.76 → 2.84  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.76 → 2.84  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 2.52 → 3.57  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 2.52 → 3.57  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 2.1 → 2.2  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 2.1 → 2.2  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 3.25 → 2.35  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 3.25 → 2.35  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.6 → 1.51  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.6 → 1.51  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.12 → 1.76  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.12 → 1.76  [REVIEW: pricing]
- Price history: 22 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B200/1x/30cpu-170gb-180gb`: on_demand 10.1 → 9.8  [REVIEW: pricing]; spot 4.04 → 4.9  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/2x/60cpu-340gb-360gb`: on_demand 10.1 → 9.79  [REVIEW: pricing]; spot 4.04 → 4.9  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/4x/120cpu-680gb-720gb`: on_demand 10.1 → 9.8  [REVIEW: pricing]; spot 4.04 → 4.9  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/8x/240cpu-1360gb-1440gb`: on_demand 10.1 → 9.8  [REVIEW: pricing]; spot 4.04 → 4.9  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.59 → 1.54  [REVIEW: pricing]; spot 0.64 → 0.77  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.59 → 1.54  [REVIEW: pricing]; spot 0.64 → 0.77  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 3.24 → 3.21  [REVIEW: pricing]; spot 1.3 → 1.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 3.24 → 3.21  [REVIEW: pricing]; spot 1.3 → 1.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 3.24 → 3.21  [REVIEW: pricing]; spot 1.3 → 1.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 3.24 → 3.21  [REVIEW: pricing]; spot 1.3 → 1.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/1x/10cpu-60gb-48gb`: spot 0.69 → 0.88  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/2x/20cpu-120gb-96gb`: spot 0.69 → 0.88  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/4x/40cpu-240gb-192gb`: spot 0.69 → 0.88  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/8x/80cpu-480gb-384gb`: spot 0.69 → 0.88  [REVIEW: pricing]
- Price history: 14 changed observation(s) appended to `data/price-history/verda.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 1c80e8aea585
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 1277306379e8
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 813a1877859b
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 8250137c8aa7
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 53bbaaf3d73a
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 30fb409ad7bb
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 ed22f1caea66
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 718c3fc65472
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 d793792ed0d8
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 a191607fdbb7
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 84fb79231e22
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 e4e89d3a8660
- `jl gpus --json` 3556 B sha1 2b79acb4b504
- `https://jarvislabs.ai/pricing` 183273 B sha1 15c1aa294d8e
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 116423 B sha1 f622e895eb1a
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 115757 B sha1 fbb96a0c8a14
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 115446 B sha1 f6b0f0dc6975
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 116066 B sha1 cb6a8a55196f
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 116011 B sha1 85c414b051f9
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 115690 B sha1 2c66c165fe95
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 115098 B sha1 b66e58b9d5e1
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 115857 B sha1 089913421771
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 116148 B sha1 d653c6e014c4
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 115256 B sha1 7b63e7ea405f
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 115210 B sha1 6d4ed8f26f7b
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 116146 B sha1 b9a9311ce69a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 115528 B sha1 ae421fa105a6
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 115190 B sha1 0d9cf55402d8
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115832 B sha1 42d7ecf6cd7a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115776 B sha1 2f34b45148ed
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 115452 B sha1 da240de10498
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114851 B sha1 d78d58d02c89
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115863 B sha1 418bb73eb42b
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 116170 B sha1 230bcd3c5ee4
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 115278 B sha1 ed2976510deb
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 115209 B sha1 bae2b1f26399
- `https://neysa.ai/pricing/` 332215 B sha1 2d58f0714952
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 118013 B sha1 7f3fc02452d6
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 e26b56194c1d
- `https://cyfuture.ai/pricing` 527214 B sha1 00f22ed147df
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47032 B sha1 3fe972c9b092
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 38307 B sha1 a7254a42ed84
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21596 B sha1 1972691318d0
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 8138162 B sha1 128685c0b858
- `https://nebius.com/prices` 294113 B sha1 ba05531a4175
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3544 B sha1 4c75ee8342a0
- `https://api.verda.com/v1/instance-types` 213884 B sha1 f7c3c50dddad
- `https://www.hyperstack.cloud/gpu-pricing` 341630 B sha1 7a0f583a6ce9

