# Pricing refresh 2026-12-05 00:05 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=86, unchanged=348, stale=16, retired=0, failed=0, price_rows=100

## e2e-networks

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- STALE `skus/e2e-networks/IN-DEL/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/e2e-networks/IN-DEL/H200/4x/standard.json` — no current source covers H200 4x; left for human review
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

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: on_demand 3.06 → 3.07  [REVIEW: pricing]

## leapswitch

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 4.09, 6: 3.83, 12: 3.06} → {1: 4.09, 6: 3.83, 12: 3.07}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: committed {1: 2.28, 6: 2.03, 12: 1.67} → {1: 2.28, 6: 2.03, 12: 1.68}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: on_demand 3.2 → 3.21  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 9 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: committed {3: 5.1, 6: 4.53, 12: 4.02, 36: 3.81, 48: 3.62} → {3: 5.1, 6: 4.53, 12: 4.03, 36: 3.81, 48: 3.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: committed {3: 5.39, 6: 4.78, 12: 4.25, 36: 4.02, 48: 3.82} → {3: 5.39, 6: 4.78, 12: 4.25, 36: 4.03, 48: 3.82}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: committed {3: 4.2, 6: 3.73, 12: 3.31, 36: 3.14, 48: 2.99} → {3: 4.21, 6: 3.73, 12: 3.31, 36: 3.14, 48: 2.99}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: committed {3: 4.2, 6: 3.73, 12: 3.32, 36: 3.14, 48: 2.98} → {3: 4.21, 6: 3.73, 12: 3.32, 36: 3.14, 48: 2.98}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: committed {3: 2.44, 6: 2.16, 12: 1.92, 36: 1.83, 48: 1.73} → {3: 2.44, 6: 2.16, 12: 1.93, 36: 1.83, 48: 1.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.44, 6: 2.17, 12: 1.92, 36: 1.82, 48: 1.73} → {3: 2.44, 6: 2.17, 12: 1.93, 36: 1.82, 48: 1.73}  [REVIEW: pricing]
- Price history: 11 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: committed {6: 5.09, 12: 5.09, 24: 5.09, 36: 4.06, 48: 3.4, 60: 3.0} → {6: 5.09, 12: 5.09, 24: 5.09, 36: 4.07, 48: 3.4, 60: 3.0}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: committed {1: 5.66, 3: 5.49, 6: 5.38, 12: 5.21} → {1: 5.67, 3: 5.5, 6: 5.38, 12: 5.21}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: committed {1: 2.56, 3: 2.49, 6: 2.44, 12: 2.36} → {1: 2.57, 3: 2.49, 6: 2.44, 12: 2.36}  [REVIEW: pricing]
- Price history: 5 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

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
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.9794 (2026-12-04, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.99 → 2.97  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.99 → 2.97  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.99 → 2.97  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.04 → 3.02  [REVIEW: pricing]; committed {1: 2.89} → {1: 2.87}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.04 → 3.02  [REVIEW: pricing]; committed {1: 2.89} → {1: 2.87}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.04 → 3.02  [REVIEW: pricing]; committed {1: 2.89} → {1: 2.87}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.7 → 5.67  [REVIEW: pricing]; committed {1: 5.7} → {1: 5.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.7 → 5.67  [REVIEW: pricing]; committed {1: 5.7} → {1: 5.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.66 → 1.65  [REVIEW: pricing]; committed {1: 1.66} → {1: 1.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.66 → 1.65  [REVIEW: pricing]; committed {1: 1.66} → {1: 1.65}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: on_demand 1.64 → 1.63  [REVIEW: pricing]; committed {1: 1.64} → {1: 1.63}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/2x/l40s-180`: on_demand 1.52 → 1.51  [REVIEW: pricing]; committed {1: 1.5} → {1: 1.49}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/4x/l40s-360`: on_demand 1.52 → 1.51  [REVIEW: pricing]; committed {1: 1.5} → {1: 1.49}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/1x/l40s-90`: on_demand 1.52 → 1.51  [REVIEW: pricing]; committed {1: 1.5} → {1: 1.49}  [REVIEW: pricing]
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 12.49 → 17.4  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 12.49 → 17.4  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 0.99 → 1.0  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 0.99 → 1.0  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 15.0 → 2.7  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 15.0 → 2.7  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 2.37 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 2.37 → 2.1  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 3.2 → 1.8  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 3.2 → 1.8  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 1.25 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 1.25 → 0.79  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.33 → 1.7  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.33 → 1.7  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 2.0 → 1.09  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 2.0 → 1.09  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 0.99 → 1.0  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 0.99 → 1.0  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 0.79 → 1.38  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 0.79 → 1.38  [REVIEW: pricing]
- Price history: 20 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B300/1x/30cpu-255gb-268gb`: on_demand 13.31 → 13.57  [REVIEW: pricing]; spot 6.66 → 6.79  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/2x/60cpu-510gb-536gb`: on_demand 13.31 → 13.57  [REVIEW: pricing]; spot 6.66 → 6.79  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/4x/120cpu-1020gb-1072gb`: on_demand 13.31 → 13.57  [REVIEW: pricing]; spot 6.66 → 6.79  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B300/8x/240cpu-2040gb-2144gb`: on_demand 13.31 → 13.57  [REVIEW: pricing]; spot 6.66 → 6.79  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/1x/30cpu-170gb-180gb`: on_demand 10.19 → 10.39  [REVIEW: pricing]; spot 5.09 → 5.2  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/2x/60cpu-340gb-360gb`: on_demand 10.19 → 10.39  [REVIEW: pricing]; spot 5.09 → 5.2  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/4x/120cpu-680gb-720gb`: on_demand 10.19 → 10.39  [REVIEW: pricing]; spot 5.09 → 5.2  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/8x/240cpu-1360gb-1440gb`: on_demand 10.19 → 10.39  [REVIEW: pricing]; spot 5.09 → 5.2  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/1x/44cpu-170gb-141gb`: on_demand 7.18 → 7.33  [REVIEW: pricing]; spot 3.59 → 3.67  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/2x/88cpu-340gb-282gb`: on_demand 7.18 → 7.33  [REVIEW: pricing]; spot 3.59 → 3.66  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/4x/176cpu-680gb-564gb`: on_demand 7.18 → 7.33  [REVIEW: pricing]; spot 3.59 → 3.67  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H200/8x/176cpu-1360gb-1128gb`: on_demand 7.18 → 7.33  [REVIEW: pricing]; spot 3.59 → 3.67  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/30cpu-120gb-80gb`: on_demand 5.51 → 5.56  [REVIEW: pricing]; spot 2.75 → 2.78  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/1x/32cpu-170gb-80gb`: on_demand 5.51 → 5.56  [REVIEW: pricing]; spot 2.75 → 2.78  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/2x/80cpu-340gb-160gb`: on_demand 5.51 → 5.57  [REVIEW: pricing]; spot 2.75 → 2.78  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/4x/176cpu-680gb-320gb`: on_demand 5.51 → 5.56  [REVIEW: pricing]; spot 2.75 → 2.78  [REVIEW: pricing]
- CHANGED `verda/EU-FI/H100/8x/176cpu-1360gb-640gb`: on_demand 5.51 → 5.56  [REVIEW: pricing]; spot 2.75 → 2.78  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-80gb`: on_demand 2.54 → 2.57  [REVIEW: pricing]; spot 1.27 → 1.29  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.76 → 1.77  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/2x/44cpu-240gb-160gb`: on_demand 2.54 → 2.57  [REVIEW: pricing]; spot 1.27 → 1.29  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/4x/88cpu-480gb-320gb`: on_demand 2.54 → 2.57  [REVIEW: pricing]; spot 1.27 → 1.29  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-640gb`: on_demand 2.54 → 2.57  [REVIEW: pricing]; spot 1.27 → 1.28  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.76 → 1.77  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 3.04 → 3.1  [REVIEW: pricing]; spot 1.52 → 1.55  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 3.04 → 3.1  [REVIEW: pricing]; spot 1.52 → 1.55  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 3.04 → 3.1  [REVIEW: pricing]; spot 1.52 → 1.55  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 3.04 → 3.1  [REVIEW: pricing]; spot 1.52 → 1.55  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/1x/20cpu-60gb-48gb`: on_demand 2.08 → 2.02  [REVIEW: pricing]; spot 1.04 → 1.01  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/2x/40cpu-120gb-96gb`: on_demand 2.08 → 2.02  [REVIEW: pricing]; spot 1.04 → 1.01  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/4x/80cpu-240gb-192gb`: on_demand 2.08 → 2.02  [REVIEW: pricing]; spot 1.04 → 1.01  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/8x/160cpu-480gb-384gb`: on_demand 2.08 → 2.02  [REVIEW: pricing]; spot 1.04 → 1.01  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/1x/10cpu-60gb-48gb`: on_demand 1.71 → 1.72  [REVIEW: pricing]; spot 0.85 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/2x/20cpu-120gb-96gb`: on_demand 1.71 → 1.72  [REVIEW: pricing]; spot 0.85 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/4x/40cpu-240gb-192gb`: on_demand 1.71 → 1.72  [REVIEW: pricing]; spot 0.85 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX 6000 Ada/8x/80cpu-480gb-384gb`: on_demand 1.71 → 1.72  [REVIEW: pricing]; spot 0.85 → 0.86  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/1x/10cpu-60gb-48gb`: on_demand 0.93 → 0.94  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/2x/20cpu-120gb-96gb`: on_demand 0.93 → 0.94  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/4x/40cpu-240gb-192gb`: on_demand 0.93 → 0.94  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX A6000/8x/80cpu-480gb-384gb`: on_demand 0.93 → 0.94  [REVIEW: pricing]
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 8b4cb258ef60
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 8636e2028b52
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 b769e81fbcde
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 06714b540c65
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 a0da7ee757ed
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 09271b3a417b
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 ca5dd31ec3c0
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 88ea126203d1
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 bebf0d55c37d
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 8af17a1e82d5
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 609dcaeeae50
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1547 B sha1 2f638200043a
- `jl gpus --json` 3240 B sha1 09cc778f5413
- `https://jarvislabs.ai/pricing` 166809 B sha1 35ddbbc8b7d6
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 114965 B sha1 fcafe10b74d8
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114299 B sha1 29a06971a24c
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 113988 B sha1 b2bf37093c7b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 114618 B sha1 9cd5cbacd798
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 114553 B sha1 812b1fef3c88
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 114232 B sha1 4e3486c6ef57
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 113640 B sha1 711605f1b916
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 114662 B sha1 09a48b7821f4
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 114953 B sha1 552db6969c3f
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 114061 B sha1 c949742e8718
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 114015 B sha1 1122e90f841f
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 114951 B sha1 14fa240ee6ab
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114333 B sha1 fb563c439ec0
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 113995 B sha1 d700a66e6736
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 114637 B sha1 fdf7ef837b84
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 114581 B sha1 dc0ddec874a5
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114257 B sha1 cefaa9db131b
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 113656 B sha1 4429e0103acd
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 114668 B sha1 a796787af9b7
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 114975 B sha1 db3962827c74
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 114083 B sha1 251de3b78951
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 114014 B sha1 770eab4f9c32
- `https://neysa.ai/pricing/` 334020 B sha1 106af717a77b
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 120560 B sha1 c407e902c9ee
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 c099f3f4e735
- `https://cyfuture.ai/pricing` 523491 B sha1 e52da57c836b
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 301300 B sha1 7c3b271b4d22
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 80e8b4ffdc51
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47035 B sha1 8023d5d35c33
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35945 B sha1 56faebee5d1d
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21667 B sha1 ab13d6cce946
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 199fc022c34a
- `https://nebius.com/prices` 282288 B sha1 6deac6ff3991
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3525 B sha1 f9e6b4a68a2d
- `https://api.verda.com/v1/instance-types` 197719 B sha1 57d798aeabf0
- `https://www.hyperstack.cloud/gpu-pricing` 226075 B sha1 9f26a341801a

