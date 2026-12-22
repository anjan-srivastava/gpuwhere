# Pricing refresh 2026-12-22 00:07 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=72, unchanged=367, stale=16, retired=0, failed=0, price_rows=85

## e2e-networks

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.4} → {3: 7.39}  [REVIEW: pricing]
- CHANGED `e2e-networks/IN-DEL/H100/1x/standard`: committed {3: 3.77} → {3: 3.76}  [REVIEW: pricing]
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

## acecloud

- CHANGED `acecloud/IN-NOI/L40S/1x/n-l40s-64`: on_demand 1.87 → 1.5  [REVIEW: pricing]; committed {1: 1.5, 6: 1.42, 12: 1.35} → {6: 1.42, 12: 1.35}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/1x/n-l40s-128`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/2x/n-l40s-192`: on_demand 2.06 → 1.65  [REVIEW: pricing]; committed {1: 1.65, 6: 1.57, 12: 1.49} → {6: 1.57, 12: 1.49}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/2x/n-l40s-256`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/4x/n-l40s-512`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- Price history: 5 changed observation(s) appended to `data/price-history/acecloud.jsonl`
- Listed but not a SKU: RTX 8000 is listed in the AceCloud GPU menu without a plan page or specs; no accelerator file, so not modelled.

## neysa

- no changes

## nxtgen

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `nxtgen/IN/H200/8x/standard`: committed {1: 2.47, 6: 2.47, 12: 1.97} → {1: 2.46, 6: 2.46, 12: 1.97}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/H100/1x/standard`: on_demand 2.68 → 2.67  [REVIEW: pricing]
- Price history: 2 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.23, 6: 7.72, 12: 6.17} → {1: 5.66, 6: 5.09, 12: 4.88}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.23, 6: 7.72, 12: 6.17} → {1: 5.66, 6: 5.09, 12: 4.88}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.17, 6: 5.79, 12: 4.63} → {1: 5.66, 6: 5.09, 12: 4.88}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.12, 6: 3.86, 12: 3.09} → {1: 5.66, 6: 5.09, 12: 4.88}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.32} → {1: 2.62, 6: 2.47, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.32} → {1: 2.62, 6: 2.47, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.32} → {1: 2.62, 6: 2.47, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: committed {1: 2.62, 6: 2.47, 12: 2.32} → {1: 2.62, 6: 2.47, 12: 2.31}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/2x/standard`: committed {1: 0.79, 6: 0.71, 12: 0.64} → {1: 0.78, 6: 0.71, 12: 0.64}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/2x/standard`: on_demand 2.94 → 2.93  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/8x/standard`: committed {1: 2.28, 6: 2.03, 12: 1.67} → {1: 2.27, 6: 2.02, 12: 1.67}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/1x/standard`: committed {1: 3.21, 6: 2.85, 12: 2.37} → {1: 3.2, 6: 2.85, 12: 2.37}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.53 → 3.52  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/4x/standard`: committed {1: 3.11, 6: 2.74, 12: 2.25} → {1: 3.11, 6: 2.73, 12: 2.25}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.46 → 3.45  [REVIEW: pricing]; committed {1: 3.08, 6: 2.71, 12: 2.23} → {1: 3.08, 6: 2.7, 12: 2.23}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: committed {1: 2.12, 6: 2.1, 12: 2.03} → {1: 2.12, 6: 2.1, 12: 2.02}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/4x/standard`: committed {1: 2.06, 6: 2.01, 12: 1.93} → {1: 2.06, 6: 2.01, 12: 1.92}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/4x/standard`: on_demand 1.08 → 1.07  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/Gaudi 2/8x/standard`: committed {1: 0.85, 6: 0.71, 12: 0.61} → {1: 0.85, 6: 0.71, 12: 0.6}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/2x/standard`: on_demand 3.2 → 3.19  [REVIEW: pricing]; committed {1: 2.3, 6: 1.9, 12: 1.57} → {1: 2.3, 6: 1.89, 12: 1.56}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 23 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.29 → 5.28  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: committed {3: 5.59, 6: 4.96, 12: 4.41, 36: 4.18, 48: 3.97} → {3: 5.59, 6: 4.96, 12: 4.41, 36: 4.17, 48: 3.97}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: committed {3: 4.24, 6: 3.76, 12: 3.34, 36: 3.16, 48: 3.01} → {3: 4.23, 6: 3.76, 12: 3.33, 36: 3.16, 48: 3.01}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.89 → 4.88  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: committed {3: 4.24, 6: 3.76, 12: 3.34, 36: 3.16, 48: 3.01} → {3: 4.23, 6: 3.76, 12: 3.34, 36: 3.16, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.89 → 4.88  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.15 → 5.14  [REVIEW: pricing]; committed {3: 5.0, 6: 4.44, 12: 3.95, 36: 3.74, 48: 3.55} → {3: 5.0, 6: 4.44, 12: 3.95, 36: 3.73, 48: 3.55}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h64-h200nvl-2x-olu`: committed {3: 5.71, 6: 5.07, 12: 4.51, 36: 4.27, 48: 4.06} → {3: 5.71, 6: 5.07, 12: 4.5, 36: 4.27, 48: 4.05}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: on_demand 4.89 → 4.88  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.62} → {3: 2.29, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: committed {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.72, 48: 1.63} → {3: 2.29, 6: 2.04, 12: 1.81, 36: 1.72, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.84, 48: 1.74} → {3: 2.46, 6: 2.18, 12: 1.94, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-d48-l4-4x-olu`: on_demand 1.05 → 1.04  [REVIEW: pricing]; committed {3: 1.02, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72} → {3: 1.01, 6: 0.9, 12: 0.8, 36: 0.76, 48: 0.72}  [REVIEW: pricing]
- Price history: 17 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: on_demand 4.64 → 4.63  [REVIEW: pricing]; committed {6: 4.12, 12: 3.81, 24: 3.4} → {6: 4.11, 12: 3.81, 24: 3.4}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.41, 24: 12.35, 36: 9.78, 48: 8.23, 60: 6.68} → {12: 14.4, 24: 12.34, 36: 9.78, 48: 8.23, 60: 6.68}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: on_demand 6.46 → 6.45  [REVIEW: pricing]; committed {1: 5.83, 3: 5.65, 6: 5.54, 12: 5.36} → {1: 5.82, 3: 5.65, 6: 5.53, 12: 5.36}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: committed {1: 5.74, 3: 5.56, 6: 5.45, 12: 5.28} → {1: 5.73, 3: 5.56, 6: 5.45, 12: 5.27}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: on_demand 6.34 → 6.33  [REVIEW: pricing]; committed {1: 5.71, 3: 5.53, 6: 5.42, 12: 5.25} → {1: 5.7, 3: 5.53, 6: 5.42, 12: 5.25}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: committed {1: 2.58, 3: 2.51, 6: 2.45, 12: 2.38} → {1: 2.58, 3: 2.5, 6: 2.45, 12: 2.38}  [REVIEW: pricing]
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
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.3751 (2026-12-21, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: committed {1: 2.84} → {1: 2.85}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: committed {1: 2.84} → {1: 2.85}  [REVIEW: pricing]
- Price history: 6 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 7.89 → 7.0  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 7.89 → 7.0  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 6.99 → 9.49  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 6.99 → 9.49  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 4.59 → 7.88  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 4.59 → 7.88  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 3.9 → 5.0  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 3.9 → 5.0  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 5.22 → 5.3  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 5.22 → 5.3  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.77 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.77 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 4.05 → 3.23  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 4.05 → 3.23  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 2.18 → 2.31  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 2.18 → 2.31  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 3.24 → 2.96  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 3.24 → 2.96  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.52 → 1.71  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.52 → 1.71  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.23 → 1.68  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.23 → 1.68  [REVIEW: pricing]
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 aa00bdd02e46
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 6d002e0c98c8
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 abc0aa6fdd68
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 a506582856bb
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 06b7fef8e559
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 9b65f04c3dea
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 dbbff3c9ddf1
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 94aa23020f40
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 02f49dbe02a4
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 0af90356e6dd
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 c80cd4940f54
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 5a561d50d6cd
- `jl gpus --json` 3233 B sha1 46427d06b761
- `https://jarvislabs.ai/pricing` 182215 B sha1 f2878a55bdbd
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 115734 B sha1 94529425caa2
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 115068 B sha1 0889e01e0d9e
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 114757 B sha1 28c553f37786
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 115377 B sha1 75622f2c08bd
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 115322 B sha1 0adbf4e1606c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 115001 B sha1 f0ead6861e1d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 114409 B sha1 98a28ee2695f
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 115431 B sha1 f4401e4aac62
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 115722 B sha1 c1fc52172a3b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 114830 B sha1 ceabe0cff29b
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 114784 B sha1 5c69a2089ef4
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 115720 B sha1 ee905411966c
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 115102 B sha1 11251d40862f
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 114501 B sha1 7776516d157e
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115143 B sha1 00066578d247
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115087 B sha1 574f57411aa4
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114763 B sha1 1f6baaf17d94
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114162 B sha1 45998b849086
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115174 B sha1 53d7627fcde1
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 115481 B sha1 ce59663a6608
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 114589 B sha1 fd53a2d87da9
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 114520 B sha1 597551a2d4f0
- `https://neysa.ai/pricing/` 332662 B sha1 5835d3fd25e5
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 113575 B sha1 ab1ca3d04cf5
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 39e928be32ff
- `https://cyfuture.ai/pricing` 527214 B sha1 0210c6c18a1f
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47035 B sha1 5464c08a8621
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 37950 B sha1 4c86225f028c
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21669 B sha1 38eba54ff39a
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 8138162 B sha1 128685c0b858
- `https://nebius.com/prices` 287788 B sha1 e445d01233f4
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3541 B sha1 3e953eacde63
- `https://api.verda.com/v1/instance-types` 213871 B sha1 e3ea5ac2c17b
- `https://www.hyperstack.cloud/gpu-pricing` 339472 B sha1 1c3f7710a794

