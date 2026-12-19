# Pricing refresh 2026-12-19 00:02 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=57, unchanged=382, stale=16, retired=0, failed=0, price_rows=68

## e2e-networks

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/A100/1x/standard`: spot 0.72 → 0.71  [REVIEW: pricing]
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

- CHANGED `acecloud/IN-NOI/L40S/1x/n-l40s-64`: on_demand 1.87 → 1.5  [REVIEW: pricing]; committed {1: 1.5, 6: 1.42, 12: 1.35} → {6: 1.42, 12: 1.35}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/1x/n-l40s-128`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/2x/n-l40s-192`: on_demand 2.06 → 1.65  [REVIEW: pricing]; committed {1: 1.65, 6: 1.57, 12: 1.49} → {6: 1.57, 12: 1.49}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/2x/n-l40s-256`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-NOI/L40S/4x/n-l40s-512`: on_demand 2.27 → 1.82  [REVIEW: pricing]; committed {1: 1.82, 6: 1.73, 12: 1.64} → {6: 1.73, 12: 1.64}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/1x/n-h200-16-128`: on_demand 4.52 → 3.61  [REVIEW: pricing]; committed {1: 3.61, 6: 3.43, 12: 3.25} → {6: 3.43, 12: 3.25}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/1x/n-h200-24-192`: on_demand 4.87 → 3.9  [REVIEW: pricing]; committed {1: 3.9, 6: 3.7, 12: 3.51} → {6: 3.7, 12: 3.51}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/1x/n-h200-28-282`: on_demand 5.37 → 4.3  [REVIEW: pricing]; committed {1: 4.3, 6: 4.08, 12: 3.87} → {6: 4.08, 12: 3.87}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/2x/n-h200-48-384`: on_demand 4.88 → 3.9  [REVIEW: pricing]; committed {1: 3.9, 6: 3.7, 12: 3.51} → {6: 3.7, 12: 3.51}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/2x/n-h200-56-564`: on_demand 5.37 → 4.3  [REVIEW: pricing]; committed {1: 4.3, 6: 4.08, 12: 3.87} → {6: 4.08, 12: 3.87}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/H200/4x/n-h200-96-768`: on_demand 4.88 → 3.9  [REVIEW: pricing]; committed {1: 3.9, 6: 3.7, 12: 3.51} → {6: 3.7, 12: 3.51}  [REVIEW: pricing]; billing_model hourly → monthly
- Price history: 11 changed observation(s) appended to `data/price-history/acecloud.jsonl`
- Listed but not a SKU: RTX 8000 is listed in the AceCloud GPU menu without a plan page or specs; no accelerator file, so not modelled.

## neysa

- no changes

## nxtgen

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `nxtgen/IN/H100/1x/standard`: committed {1: 2.15, 6: 2.15, 12: 1.71} → {1: 2.14, 6: 2.14, 12: 1.71}  [REVIEW: pricing]
- Price history: 2 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.23, 6: 7.72, 12: 6.18} → {1: 8.23, 6: 7.72, 12: 6.17}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.23, 6: 7.72, 12: 6.18} → {1: 8.23, 6: 7.72, 12: 6.17}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.18, 6: 5.79, 12: 4.63} → {1: 6.17, 6: 5.79, 12: 4.63}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: committed {1: 3.14, 6: 2.76, 12: 2.28} → {1: 3.14, 6: 2.76, 12: 2.27}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/V100/1x/standard`: on_demand 0.59 → 0.58  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/1x/standard`: on_demand 2.15 → 2.14  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: committed {1: 2.35, 6: 1.96, 12: 1.63} → {1: 2.35, 6: 1.96, 12: 1.62}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 10 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: committed {3: 5.43, 6: 4.81, 12: 4.28, 36: 4.05, 48: 3.85} → {3: 5.42, 6: 4.81, 12: 4.28, 36: 4.05, 48: 3.85}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.36 → 4.35  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: committed {3: 4.75, 6: 4.21, 12: 3.75, 36: 3.55, 48: 3.37} → {3: 4.74, 6: 4.21, 12: 3.75, 36: 3.55, 48: 3.37}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: committed {3: 5.01, 6: 4.44, 12: 3.95, 36: 3.74, 48: 3.55} → {3: 5.0, 6: 4.44, 12: 3.95, 36: 3.74, 48: 3.55}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d16-l40s-1x-olu`: committed {3: 2.1, 6: 1.87, 12: 1.66, 36: 1.57, 48: 1.5} → {3: 2.1, 6: 1.87, 12: 1.66, 36: 1.57, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.63} → {3: 2.3, 6: 2.04, 12: 1.81, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d32-l40s-2x-olu`: committed {3: 2.11, 6: 1.87, 12: 1.66, 36: 1.58, 48: 1.5} → {3: 2.11, 6: 1.87, 12: 1.66, 36: 1.58, 48: 1.49}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-d8-l4-1x-olu`: on_demand 0.98 → 0.97  [REVIEW: pricing]; committed {3: 0.94, 6: 0.85, 12: 0.75, 36: 0.7, 48: 0.67} → {3: 0.94, 6: 0.84, 12: 0.75, 36: 0.7, 48: 0.67}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/1x/gpu-h16-l4-1x-olu`: committed {3: 1.24, 6: 1.09, 12: 0.98, 36: 0.92, 48: 0.88} → {3: 1.23, 6: 1.09, 12: 0.97, 36: 0.92, 48: 0.88}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: committed {3: 1.24, 6: 1.1, 12: 0.98, 36: 0.93, 48: 0.88} → {3: 1.23, 6: 1.1, 12: 0.97, 36: 0.93, 48: 0.88}  [REVIEW: pricing]
- Price history: 13 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `yotta-shakti/IN/L40S/4x/bare-metal`: committed {6: 2.17, 12: 1.96, 24: 1.76} → {6: 2.17, 12: 1.96, 24: 1.75}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: committed {6: 5.12, 12: 5.12, 24: 5.12, 36: 4.1, 48: 3.42, 60: 3.02} → {6: 5.12, 12: 5.12, 24: 5.12, 36: 4.09, 48: 3.42, 60: 3.02}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.37 → 6.36  [REVIEW: pricing]; committed {1: 5.74, 3: 5.57, 6: 5.45, 12: 5.28} → {1: 5.74, 3: 5.56, 6: 5.45, 12: 5.28}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/4x/standard`: committed {1: 5.71, 3: 5.54, 6: 5.42, 12: 5.25} → {1: 5.71, 3: 5.53, 6: 5.42, 12: 5.25}  [REVIEW: pricing]
- Price history: 6 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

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
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.3141 (2026-12-18, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.95 → 2.94  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.95 → 2.94  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.95 → 2.94  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: committed {1: 2.85} → {1: 2.84}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: committed {1: 2.85} → {1: 2.84}  [REVIEW: pricing]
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 9.5 → 6.95  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 9.5 → 6.95  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 4.86 → 9.47  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 4.86 → 9.47  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 4.72 → 8.64  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 4.72 → 8.64  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 4.0 → 5.25  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 4.0 → 5.25  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 8.17 → 9.09  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 8.17 → 9.09  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.38 → 2.37  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.38 → 2.37  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 2.35 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 2.35 → 2.5  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 5.41 → 4.02  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 5.41 → 4.02  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.84 → 2.77  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.84 → 2.77  [REVIEW: pricing]
- Price history: 18 changed observation(s) appended to `data/price-history/nebius.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 5c8f28586fd0
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 1f3a28974479
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 3d340e84222f
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 4071d97f5ad2
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 ade0d529e9f3
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 5b550eef7240
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 35d71df88d13
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 46375dcdeed1
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 fa624b0055fa
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 32ce031bc4ce
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 22a11caa57c2
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 877790bba6a6
- `jl gpus --json` 3233 B sha1 9c52e0587c0f
- `https://jarvislabs.ai/pricing` 177757 B sha1 9193118c9828
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 115471 B sha1 7552a73f6651
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114805 B sha1 6fe0e91a06a2
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 114494 B sha1 ac2269210d86
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 115114 B sha1 73c03608d533
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 115059 B sha1 f9d0bcb20ae9
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 114738 B sha1 2a89aff87764
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 114146 B sha1 0ca1bca6bce7
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 115168 B sha1 f465fd647d8f
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 115459 B sha1 a2891f6ec58a
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 114567 B sha1 73f5ec5b40be
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 114521 B sha1 e691bdfa625e
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 115457 B sha1 ed9a6d511acd
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114839 B sha1 31e2ff047465
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 114501 B sha1 bae861c7f0ee
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115143 B sha1 18df96de1f43
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115087 B sha1 03da53e5ef26
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114763 B sha1 00e5dbba02b2
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114162 B sha1 c5f94909bc41
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115174 B sha1 418e2bc53318
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 115481 B sha1 95d361978a86
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 114589 B sha1 3c32ba80c939
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 114520 B sha1 0440ed008908
- `https://neysa.ai/pricing/` 346102 B sha1 382926dc7ab1
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 110918 B sha1 257addec9872
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 5a29070f44bc
- `https://cyfuture.ai/pricing` 527199 B sha1 289359f74748
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47032 B sha1 08a9a006d8ce
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 37866 B sha1 b61fb645e4d9
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21513 B sha1 ce8c28af7a1f
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 8138162 B sha1 128685c0b858
- `https://nebius.com/prices` 287795 B sha1 a206594b16c2
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3542 B sha1 a815fcf51a47
- `https://api.verda.com/v1/instance-types` 213871 B sha1 b0d6fd10cf7b
- `https://www.hyperstack.cloud/gpu-pricing` 266993 B sha1 04dc4a6ef89c

