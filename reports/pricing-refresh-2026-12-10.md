# Pricing refresh 2026-12-10 00:03 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=69, unchanged=365, stale=16, retired=0, failed=0, price_rows=91

## e2e-networks

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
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

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- CHANGED `nxtgen/IN/H200/8x/standard`: on_demand 3.07 → 3.08  [REVIEW: pricing]
- Price history: 1 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 8.21, 6: 7.7, 12: 6.16} → {1: 8.22, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 8.21, 6: 7.7, 12: 6.16} → {1: 8.22, 6: 7.7, 12: 6.16}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 6.16, 6: 5.77, 12: 4.62} → {1: 6.16, 6: 5.78, 12: 4.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/1x/standard`: committed {1: 0.8, 6: 0.73, 12: 0.66} → {1: 0.8, 6: 0.74, 12: 0.66}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: committed {1: 3.13, 6: 2.76, 12: 2.27} → {1: 3.14, 6: 2.76, 12: 2.27}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/2x/standard`: committed {1: 2.07, 6: 2.03, 12: 1.94} → {1: 2.08, 6: 2.03, 12: 1.94}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/A100/8x/standard`: on_demand 2.07 → 2.08  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: committed {1: 2.34, 6: 1.96, 12: 1.62} → {1: 2.35, 6: 1.96, 12: 1.62}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/4x/standard`: committed {1: 2.27, 6: 1.87, 12: 1.55} → {1: 2.28, 6: 1.87, 12: 1.55}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 23 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.27 → 5.28  [REVIEW: pricing]; committed {3: 5.13, 6: 4.55, 12: 4.04, 36: 3.83, 48: 3.64} → {3: 5.13, 6: 4.55, 12: 4.05, 36: 3.83, 48: 3.64}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: committed {3: 5.41, 6: 4.8, 12: 4.27, 36: 4.04, 48: 3.84} → {3: 5.41, 6: 4.8, 12: 4.27, 36: 4.05, 48: 3.84}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/4x/gpu-bm-d128-l40s-4x-olu`: committed {3: 3.08, 6: 2.73, 12: 2.43, 36: 2.3, 48: 2.19} → {3: 3.08, 6: 2.74, 12: 2.43, 36: 2.31, 48: 2.19}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-d16-h200nvl-1x-olu`: on_demand 4.34 → 4.35  [REVIEW: pricing]; committed {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.0} → {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.01}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.87 → 4.88  [REVIEW: pricing]; committed {3: 4.73, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.36} → {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.55, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d32-h200nvl-2x-olu`: committed {3: 4.23, 6: 3.75, 12: 3.33, 36: 3.16, 48: 3.0} → {3: 4.23, 6: 3.75, 12: 3.34, 36: 3.16, 48: 3.0}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: committed {3: 4.58, 6: 4.06, 12: 3.61, 36: 3.43, 48: 3.25} → {3: 4.58, 6: 4.06, 12: 3.62, 36: 3.43, 48: 3.25}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.87 → 4.88  [REVIEW: pricing]; committed {3: 4.74, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.37} → {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.54, 48: 3.37}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.13 → 5.14  [REVIEW: pricing]; committed {3: 4.99, 6: 4.43, 12: 3.94, 36: 3.73, 48: 3.54} → {3: 4.99, 6: 4.43, 12: 3.94, 36: 3.73, 48: 3.55}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: committed {3: 4.74, 6: 4.2, 12: 3.74, 36: 3.54, 48: 3.36} → {3: 4.74, 6: 4.21, 12: 3.74, 36: 3.54, 48: 3.36}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.62} → {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.62}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-d32-l40s-1x-olu`: committed {3: 2.45, 6: 2.17, 12: 1.93, 36: 1.84, 48: 1.74} → {3: 2.45, 6: 2.17, 12: 1.94, 36: 1.84, 48: 1.74}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-h32-l40s-2x-olu`: committed {3: 2.29, 6: 2.03, 12: 1.8, 36: 1.71, 48: 1.63} → {3: 2.29, 6: 2.03, 12: 1.81, 36: 1.71, 48: 1.63}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.45, 6: 2.18, 12: 1.93, 36: 1.83, 48: 1.74} → {3: 2.45, 6: 2.18, 12: 1.94, 36: 1.83, 48: 1.74}  [REVIEW: pricing]
- Price history: 20 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- CHANGED `yotta-shakti/IN/H100/8x/bare-metal`: committed {6: 4.11, 12: 3.8, 24: 3.39} → {6: 4.11, 12: 3.81, 24: 3.39}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B200/8x/bare-metal`: committed {6: 5.11, 12: 5.11, 24: 5.11, 36: 4.08, 48: 3.41, 60: 3.01} → {6: 5.11, 12: 5.11, 24: 5.11, 36: 4.09, 48: 3.42, 60: 3.02}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.37, 24: 12.32, 36: 9.76, 48: 8.21, 60: 6.67} → {12: 14.38, 24: 12.32, 36: 9.76, 48: 8.22, 60: 6.67}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/1x/standard`: committed {1: 5.81, 3: 5.64, 6: 5.52, 12: 5.35} → {1: 5.82, 3: 5.64, 6: 5.53, 12: 5.35}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: committed {1: 5.72, 3: 5.55, 6: 5.44, 12: 5.26} → {1: 5.72, 3: 5.55, 6: 5.44, 12: 5.27}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/1x/standard`: committed {1: 2.64, 3: 2.56, 6: 2.5, 12: 2.43} → {1: 2.64, 3: 2.56, 6: 2.51, 12: 2.43}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/L40S/2x/standard`: on_demand 3.2 → 3.21  [REVIEW: pricing]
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
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.4986 (2026-12-09, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/A100/1x/a100-180`: on_demand 2.98 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/2x/a100-360`: on_demand 2.98 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/A100/4x/a100-720`: on_demand 2.98 → 2.99  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: on_demand 3.04 → 3.05  [REVIEW: pricing]; committed {1: 2.89} → {1: 2.9}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/1x/h100-380`: on_demand 3.04 → 3.05  [REVIEW: pricing]; committed {1: 2.88} → {1: 2.89}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H100/2x/h100-760`: on_demand 3.04 → 3.05  [REVIEW: pricing]; committed {1: 2.88} → {1: 2.89}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920`: on_demand 5.69 → 5.71  [REVIEW: pricing]; committed {1: 5.69} → {1: 5.71}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/H200/8x/h200-1920-eph`: on_demand 5.69 → 5.71  [REVIEW: pricing]; committed {1: 5.69} → {1: 5.71}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/l4-180`: on_demand 0.81 → 0.82  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: committed {1: 1.66} → {1: 1.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/l4-360`: on_demand 0.81 → 0.82  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: committed {1: 1.66} → {1: 1.67}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/l4-90`: on_demand 0.81 → 0.82  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/1x/win-l4-90`: committed {1: 1.64} → {1: 1.65}  [REVIEW: pricing]
- Price history: 14 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 19.95 → 8.2  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 19.95 → 8.2  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 9.45 → 9.38  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 9.45 → 9.38  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 7.22 → 8.0  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 7.22 → 8.0  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/1x/hgx-b200-1x`: spot 3.41 → 4.76  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/B200/8x/hgx-b200-8x`: spot 3.41 → 4.76  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 4.87 → 5.28  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 4.87 → 5.28  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/1x/hgx-h200-1x`: spot 2.43 → 2.46  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H200/8x/hgx-h200-8x`: spot 2.43 → 2.46  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.35 → 2.04  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.35 → 2.04  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 2.26 → 2.55  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 2.26 → 2.55  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 1.88 → 2.0  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 1.88 → 2.0  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.16 → 3.29  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.16 → 3.29  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.75 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.75 → 3.0  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.98 → 3.5  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.98 → 3.5  [REVIEW: pricing]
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 582c19665e02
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
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1547 B sha1 b281cbc1d736
- `jl gpus --json` 3240 B sha1 d1f5b0cf7484
- `https://jarvislabs.ai/pricing` 166809 B sha1 0bdea45a43d2
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 114965 B sha1 ba7400410eaa
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 114299 B sha1 f1439db8a44d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 113988 B sha1 e118a70d9d08
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 114618 B sha1 f0b314f5ed15
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 114553 B sha1 72f854dc3f82
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 114232 B sha1 16e04f6b8b77
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 113640 B sha1 4042e20db0b1
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 114662 B sha1 0fd439707fbf
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 114953 B sha1 3a418f8900c9
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 114061 B sha1 2873fea8966d
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 114015 B sha1 2f51378b0e26
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 114951 B sha1 2c072df3b6c1
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 114333 B sha1 e94417069914
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 113995 B sha1 74cdb0f3b815
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 114637 B sha1 5354d17e5daf
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 114581 B sha1 31f2b25c6d40
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 114257 B sha1 66c2bde6568c
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 113656 B sha1 fa1ea50021f8
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 114668 B sha1 6f3f36b8bca9
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 114975 B sha1 c71d4c411a0e
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 114083 B sha1 bf1031df5106
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 114014 B sha1 fc614233a8b0
- `https://neysa.ai/pricing/` 340157 B sha1 67840ca925c0
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 120560 B sha1 c407e902c9ee
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114855 B sha1 64248f6c3afd
- `https://cyfuture.ai/pricing` 523491 B sha1 77dbed82ce2e
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302353 B sha1 4515ec24245b
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47033 B sha1 6d671f90fa08
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 35871 B sha1 d434156cbf87
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21647 B sha1 58c78449e691
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 7991523 B sha1 199fc022c34a
- `https://nebius.com/prices` 288519 B sha1 33ac48c97537
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3428 B sha1 57897f881ff0
- `https://api.verda.com/v1/instance-types` 197724 B sha1 004cf3057acf
- `https://www.hyperstack.cloud/gpu-pricing` 231069 B sha1 b7b8508039b6

