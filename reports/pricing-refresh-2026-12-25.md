# Pricing refresh 2026-12-25 00:04 UTC (all providers)

Mode: write. Pricing and confidence changes need human review (AGENTS.md).
Summary: new=0, changed=78, unchanged=357, stale=16, retired=4, failed=0, price_rows=107

## e2e-networks

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `e2e-networks/IN-DEL/B200/1x/standard`: committed {3: 7.36} → {3: 7.35}  [REVIEW: pricing]
- STALE `skus/e2e-networks/IN-DEL/H100/4x/standard.json` — no current source covers H100 4x; left for human review
- STALE `skus/e2e-networks/IN-DEL/H200/4x/standard.json` — no current source covers H200 4x; left for human review
- Price history: 1 changed observation(s) appended to `data/price-history/e2e-networks.jsonl`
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
- RETIRED `skus/jarvislabs/IN2/A100/1x/standard.json` — superseded by the jarvislabs scraper's A100 1x package(s) from the current official source.
- RETIRED `skus/jarvislabs/IN2/A100/2x/standard.json` — superseded by the jarvislabs scraper's A100 2x package(s) from the current official source.
- RETIRED `skus/jarvislabs/IN2/A100/4x/standard.json` — superseded by the jarvislabs scraper's A100 4x package(s) from the current official source.
- RETIRED `skus/jarvislabs/IN2/A100/8x/standard.json` — superseded by the jarvislabs scraper's A100 8x package(s) from the current official source.
- Price history: 4 changed observation(s) appended to `data/price-history/jarvislabs.jsonl`
- WARNING: unmapped JarvisLabs GPU 'B200'

## acecloud

- CHANGED `acecloud/IN-BOM/RTX A6000/1x/n-rtxa6000-64`: on_demand 1.16 → 0.93  [REVIEW: pricing]; committed {1: 0.93, 6: 0.88, 12: 0.83} → {6: 0.88, 12: 0.83}  [REVIEW: pricing]; billing_model hourly → monthly
- CHANGED `acecloud/IN-BOM/RTX A6000/1x/n-rtxa6000-128`: on_demand 1.57 → 1.26  [REVIEW: pricing]; committed {1: 1.26, 6: 1.2, 12: 1.13} → {6: 1.2, 12: 1.13}  [REVIEW: pricing]; billing_model hourly → monthly
- Price history: 2 changed observation(s) appended to `data/price-history/acecloud.jsonl`
- Listed but not a SKU: RTX 8000 is listed in the AceCloud GPU menu without a plan page or specs; no accelerator file, so not modelled.

## neysa

- no changes

## nxtgen

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `nxtgen/IN/H200/1x/standard`: committed {1: 2.46, 6: 2.46, 12: 1.96} → {1: 2.45, 6: 2.45, 12: 1.96}  [REVIEW: pricing]
- CHANGED `nxtgen/IN/MI325X/8x/standard`: on_demand 2.71 → 2.7  [REVIEW: pricing]
- Price history: 3 changed observation(s) appended to `data/price-history/nxtgen.jsonl`

## leapswitch

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `leapswitch/IN/H200/1x/standard`: on_demand 4.36 → 4.35  [REVIEW: pricing]
- STALE `skus/leapswitch/IN/A100/1x/standard.json` — no current source covers A100 1x; left for human review
- STALE `skus/leapswitch/IN/A40/1x/standard.json` — no current source covers A40 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A4000/1x/standard.json` — no current source covers RTX A4000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A5000/1x/standard.json` — no current source covers RTX A5000 1x; left for human review
- STALE `skus/leapswitch/IN/RTX A6000/1x/standard.json` — no current source covers RTX A6000 1x; left for human review

## cyfuture-ai

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `cyfuture-ai/IN/B300/1x/standard`: committed {1: 5.63, 6: 5.07, 12: 4.86} → {1: 5.62, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/2x/standard`: committed {1: 5.63, 6: 5.06, 12: 4.86} → {1: 5.62, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/4x/standard`: committed {1: 5.63, 6: 5.06, 12: 4.86} → {1: 5.62, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/B300/8x/standard`: committed {1: 5.63, 6: 5.06, 12: 4.86} → {1: 5.62, 6: 5.06, 12: 4.86}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/1x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.3} → {1: 2.61, 6: 2.45, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/2x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.3} → {1: 2.61, 6: 2.45, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/4x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.3} → {1: 2.61, 6: 2.45, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/RTX PRO 6000/8x/standard`: committed {1: 2.61, 6: 2.46, 12: 2.3} → {1: 2.61, 6: 2.45, 12: 2.3}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/L40S/1x/standard`: on_demand 1.34 → 1.33  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI300X/4x/standard`: committed {1: 2.29, 6: 2.04, 12: 1.68} → {1: 2.28, 6: 2.03, 12: 1.68}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/2x/standard`: on_demand 3.51 → 3.5  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/H100/8x/standard`: on_demand 3.44 → 3.43  [REVIEW: pricing]; committed {1: 3.06, 6: 2.69, 12: 2.22} → {1: 3.06, 6: 2.69, 12: 2.21}  [REVIEW: pricing]
- CHANGED `cyfuture-ai/IN/MI325X/1x/standard`: committed {1: 2.34, 6: 1.95, 12: 1.62} → {1: 2.34, 6: 1.95, 12: 1.61}  [REVIEW: pricing]
- STALE `skus/cyfuture-ai/IN/H200/1x/quote.json` — no current source covers H200 1x; left for human review
- Price history: 22 changed observation(s) appended to `data/price-history/cyfuture-ai.jsonl`

## tata-communications

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `tata-communications/IN/H100/8x/gpu-bm-d224-h100sxm-8x-olu`: on_demand 5.26 → 5.25  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d224-h200sxm-8x-olu`: on_demand 5.72 → 5.71  [REVIEW: pricing]; committed {3: 5.56, 6: 4.93, 12: 4.38, 36: 4.15, 48: 3.95} → {3: 5.55, 6: 4.93, 12: 4.38, 36: 4.15, 48: 3.94}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/8x/gpu-bm-d192-h200nvl-8x-olu`: committed {3: 5.39, 6: 4.79, 12: 4.25, 36: 4.03, 48: 3.83} → {3: 5.39, 6: 4.78, 12: 4.25, 36: 4.03, 48: 3.83}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-h16-h200nvl-1x-olu`: on_demand 4.7 → 4.69  [REVIEW: pricing]; committed {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24} → {3: 4.56, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/1x/gpu-e24-h200nvl-1x-olu`: on_demand 4.86 → 4.85  [REVIEW: pricing]; committed {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35} → {3: 4.72, 6: 4.19, 12: 3.72, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-h32-h200nvl-2x-olu`: on_demand 4.7 → 4.69  [REVIEW: pricing]; committed {3: 4.57, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24} → {3: 4.56, 6: 4.05, 12: 3.6, 36: 3.41, 48: 3.24}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-e48-h200nvl-2x-olu`: on_demand 4.86 → 4.85  [REVIEW: pricing]; committed {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35} → {3: 4.72, 6: 4.19, 12: 3.72, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/2x/gpu-d64-h200nvl-2x-olu`: on_demand 5.12 → 5.11  [REVIEW: pricing]; committed {3: 4.98, 6: 4.42, 12: 3.93, 36: 3.72, 48: 3.53} → {3: 4.97, 6: 4.41, 12: 3.92, 36: 3.71, 48: 3.53}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/H200/4x/gpu-e96-h200nvl-4x-olu`: committed {3: 4.72, 6: 4.19, 12: 3.73, 36: 3.53, 48: 3.35} → {3: 4.72, 6: 4.19, 12: 3.72, 36: 3.53, 48: 3.35}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/1x/gpu-h16-l40s-1x-olu`: committed {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.62} → {3: 2.28, 6: 2.02, 12: 1.8, 36: 1.7, 48: 1.61}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L40S/2x/gpu-d64-l40s-2x-olu`: committed {3: 2.44, 6: 2.17, 12: 1.93, 36: 1.83, 48: 1.73} → {3: 2.44, 6: 2.17, 12: 1.93, 36: 1.82, 48: 1.73}  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/2x/gpu-h32-l4-2x-olu`: on_demand 1.27 → 1.26  [REVIEW: pricing]
- CHANGED `tata-communications/IN/L4/4x/gpu-h48-l4-4x-olu`: on_demand 1.16 → 1.15  [REVIEW: pricing]
- Price history: 20 changed observation(s) appended to `data/price-history/tata-communications.jsonl`

## yotta-shakti

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `yotta-shakti/IN/B300/8x/bare-metal`: committed {12: 14.32, 24: 12.28, 36: 9.73, 48: 8.19, 60: 6.65} → {12: 14.32, 24: 12.27, 36: 9.72, 48: 8.18, 60: 6.64}  [REVIEW: pricing]
- CHANGED `yotta-shakti/IN/H100/2x/standard`: on_demand 6.33 → 6.32  [REVIEW: pricing]; committed {1: 5.7, 3: 5.53, 6: 5.42, 12: 5.25} → {1: 5.7, 3: 5.53, 6: 5.42, 12: 5.24}  [REVIEW: pricing]
- Price history: 7 changed observation(s) appended to `data/price-history/yotta-shakti.jsonl`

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
- WARNING: unmapped AWS accelerated type g7.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.8xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.12xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.48xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7.2xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.24xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- WARNING: unmapped AWS accelerated type g7e.4xlarge in Asia Pacific (Mumbai); add it to _gpu_map
- Listed but not a SKU: g5.8xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.4xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.16xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: gr6f.4xlarge (IN-BOM): gr6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.24xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.6xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.24xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.24xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.large (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.8xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.8xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.48xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.2xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g6f.2xlarge (IN-BOM): g6f (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf1.2xlarge (IN-BOM): inf1 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: p2.16xlarge (IN-BOM): p2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.4xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: inf2.48xlarge (IN-BOM): inf2 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: g5.12xlarge (IN-BOM): g5 (A10G/fractional/Trainium/Inferentia) not modelled
- Listed but not a SKU: trn2.48xlarge (IN-HYD): trn2 (A10G/fractional/Trainium/Inferentia) not modelled

## ovhcloud

- FX: USD/INR 92.8943 (2026-12-24, ECB reference rate)
- CHANGED `ovhcloud/EU-FR/H100/4x/h100-1520`: committed {1: 2.84} → {1: 2.85}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/2x/win-l4-180`: on_demand 1.63 → 1.64  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L4/4x/win-l4-360`: on_demand 1.63 → 1.64  [REVIEW: pricing]; committed {1: 1.63} → {1: 1.64}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/2x/l40s-180`: on_demand 1.49 → 1.5  [REVIEW: pricing]; committed {1: 1.47} → {1: 1.48}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/4x/l40s-360`: on_demand 1.49 → 1.5  [REVIEW: pricing]; committed {1: 1.47} → {1: 1.48}  [REVIEW: pricing]
- CHANGED `ovhcloud/EU-FR/L40S/1x/l40s-90`: on_demand 1.49 → 1.5  [REVIEW: pricing]; committed {1: 1.47} → {1: 1.48}  [REVIEW: pricing]
- Price history: 9 changed observation(s) appended to `data/price-history/ovhcloud.jsonl`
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

- CHANGED `nebius/EU-WEST2/B300/1x/hgx-b300-1x`: spot 9.49 → 9.71  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST2/B300/8x/hgx-b300-8x`: spot 9.49 → 9.71  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/1x/hgx-b300-1x`: spot 16.39 → 14.51  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH1/B300/8x/hgx-b300-8x`: spot 16.39 → 14.51  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/1x/hgx-b300-1x`: spot 7.38 → 6.76  [REVIEW: pricing]
- CHANGED `nebius/US-NORTH1/B300/8x/hgx-b300-8x`: spot 7.38 → 6.76  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/1x/hgx-b200-1x`: spot 6.5 → 6.75  [REVIEW: pricing]
- CHANGED `nebius/ME-WEST1/B200/8x/hgx-b200-8x`: spot 6.5 → 6.75  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/1x/hgx-h200-1x`: spot 2.84 → 4.08  [REVIEW: pricing]
- CHANGED `nebius/EU-WEST1/H200/8x/hgx-h200-8x`: spot 2.84 → 4.08  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/1x/hgx-h200-1x`: spot 3.57 → 3.48  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/H200/8x/hgx-h200-8x`: spot 3.57 → 3.48  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/1x/hgx-h100-1x`: spot 2.2 → 2.77  [REVIEW: pricing]
- CHANGED `nebius/EU-NORTH1/H100/8x/hgx-h100-8x`: spot 2.2 → 2.77  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 2.35 → 2.57  [REVIEW: pricing]
- CHANGED `nebius/US-CENTRAL1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 2.35 → 2.57  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.51 → 1.87  [REVIEW: pricing]
- CHANGED `nebius/EU-SOUTH1/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.51 → 1.87  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/1x/rtx-pro-6000-1x`: spot 1.76 → 1.55  [REVIEW: pricing]
- CHANGED `nebius/UK-SOUTH2/RTX PRO 6000/8x/rtx-pro-6000-8x`: spot 1.76 → 1.55  [REVIEW: pricing]
- Price history: 21 changed observation(s) appended to `data/price-history/nebius.jsonl`
- Listed but not a SKU: NVIDIA L40S with Intel CPU: on-demand published only as a 'from' range
- Listed but not a SKU: NVIDIA L40S with AMD CPU: on-demand published only as a 'from' range

## verda

- CHANGED `verda/EU-FI/B200/1x/30cpu-170gb-180gb`: on_demand 9.8 → 9.4  [REVIEW: pricing]; spot 4.9 → 3.76  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/2x/60cpu-340gb-360gb`: on_demand 9.79 → 9.4  [REVIEW: pricing]; spot 4.9 → 3.76  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/4x/120cpu-680gb-720gb`: on_demand 9.8 → 9.4  [REVIEW: pricing]; spot 4.9 → 3.76  [REVIEW: pricing]
- CHANGED `verda/EU-FI/B200/8x/240cpu-1360gb-1440gb`: on_demand 9.8 → 9.4  [REVIEW: pricing]; spot 4.9 → 3.76  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-80gb`: on_demand 2.15 → 2.07  [REVIEW: pricing]; spot 0.86 → 0.83  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/1x/22cpu-120gb-40gb`: on_demand 1.54 → 1.51  [REVIEW: pricing]; spot 0.77 → 0.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/2x/44cpu-240gb-160gb`: on_demand 2.15 → 2.07  [REVIEW: pricing]; spot 0.86 → 0.83  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/4x/88cpu-480gb-320gb`: on_demand 2.15 → 2.07  [REVIEW: pricing]; spot 0.86 → 0.83  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-640gb`: on_demand 2.15 → 2.07  [REVIEW: pricing]; spot 0.86 → 0.83  [REVIEW: pricing]
- CHANGED `verda/EU-FI/A100/8x/176cpu-960gb-320gb`: on_demand 1.54 → 1.51  [REVIEW: pricing]; spot 0.77 → 0.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/1x/30cpu-90gb-96gb`: on_demand 3.21 → 3.15  [REVIEW: pricing]; spot 1.6 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/2x/60cpu-180gb-192gb`: on_demand 3.21 → 3.15  [REVIEW: pricing]; spot 1.6 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/4x/120cpu-360gb-384gb`: on_demand 3.21 → 3.15  [REVIEW: pricing]; spot 1.6 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/RTX PRO 6000/8x/240cpu-720gb-768gb`: on_demand 3.21 → 3.15  [REVIEW: pricing]; spot 1.6 → 1.26  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/1x/20cpu-60gb-48gb`: on_demand 1.55 → 1.49  [REVIEW: pricing]; spot 0.62 → 0.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/2x/40cpu-120gb-96gb`: on_demand 1.55 → 1.49  [REVIEW: pricing]; spot 0.62 → 0.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/4x/80cpu-240gb-192gb`: on_demand 1.55 → 1.49  [REVIEW: pricing]; spot 0.62 → 0.6  [REVIEW: pricing]
- CHANGED `verda/EU-FI/L40S/8x/160cpu-480gb-384gb`: on_demand 1.55 → 1.49  [REVIEW: pricing]; spot 0.62 → 0.6  [REVIEW: pricing]
- Price history: 18 changed observation(s) appended to `data/price-history/verda.jsonl`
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

- `https://www.e2enetworks.com/pricing.json` 21772 B sha1 05187c41fcbf
- `https://www.e2enetworks.com/gpus/nvidia-b200.md` 6473 B sha1 042bb5a45bf2
- `https://www.e2enetworks.com/gpus/nvidia-h200.md` 4966 B sha1 e74681b45d8b
- `https://www.e2enetworks.com/gpus/nvidia-h100.md` 5014 B sha1 4df57e4996c8
- `https://www.e2enetworks.com/gpus/nvidia-rtx-pro-6000.md` 8357 B sha1 5c8fbdf24f41
- `https://www.e2enetworks.com/gpus/nvidia-a100-80gb.md` 4890 B sha1 df86073edc47
- `https://www.e2enetworks.com/gpus/nvidia-a100-40gb.md` 4975 B sha1 6921388e3e29
- `https://www.e2enetworks.com/gpus/nvidia-a40.md` 4822 B sha1 9f8a6079ebe9
- `https://www.e2enetworks.com/gpus/nvidia-l40s.md` 4795 B sha1 5173d1ee433d
- `https://www.e2enetworks.com/gpus/nvidia-a30.md` 4787 B sha1 751baed9eca2
- `https://www.e2enetworks.com/gpus/nvidia-l4.md` 4789 B sha1 1f8c3d7fba61
- `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` 1546 B sha1 074f674a48cb
- `jl gpus --json` 3226 B sha1 4045b887c360
- `https://jarvislabs.ai/pricing` 193725 B sha1 3e329b5abfca
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h200-nvl/` 116160 B sha1 ee606b626a5d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-h100-hgx/` 115494 B sha1 c45174ed9f5d
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a100-80gb/` 115183 B sha1 2b5a0de2f11e
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l40s-48gb/` 115803 B sha1 33a72ee2453b
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-l4-24gb/` 115748 B sha1 9f18f8c22db9
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a30-24gb/` 115690 B sha1 f556dd7c0fbf
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-a2-16gb/` 115098 B sha1 7198caf707d6
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-6000-96gb/` 116120 B sha1 446c924a2a94
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-pro-4500/` 116411 B sha1 46c805810b40
- `https://acecloud.ai/pricing/linux/usd/noida/nvidia-rtx-6000-ada-48gb/` 115519 B sha1 19e04d930f29
- `https://acecloud.ai/pricing/linux/usd/noida/rtx-a6000-48gb/` 115473 B sha1 ed59b6697481
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h200-nvl/` 116146 B sha1 72e596f7ebbe
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-h100-hgx/` 115528 B sha1 be84465f1858
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a100-80gb/` 115190 B sha1 86e3fbbbd7a3
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l40s-48gb/` 115832 B sha1 9b05995b2b45
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-l4-24gb/` 115776 B sha1 9a4b23db1b9a
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a30-24gb/` 115452 B sha1 df2688ab965d
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-a2-16gb/` 114851 B sha1 c1e3f671c0d7
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-6000-96gb/` 115863 B sha1 c74f990c9d95
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-pro-4500/` 116170 B sha1 10639faa9e3c
- `https://acecloud.ai/pricing/linux/usd/mumbai/nvidia-rtx-6000-ada-48gb/` 115278 B sha1 0cae4e420911
- `https://acecloud.ai/pricing/linux/usd/mumbai/rtx-a6000-48gb/` 115205 B sha1 2403628701fb
- `https://neysa.ai/pricing/` 332218 B sha1 17cfe70cd078
- `https://speedcloud.nxtgen.com/` 166358 B sha1 eb2fea440b64
- `https://speedcloud.nxtgen.com/aiinstances.html` 63867 B sha1 be68dcfe5ab3
- `https://leapswitch.com/gpu-cloud/` 118013 B sha1 8c7be62ab86f
- `https://service.leapswitch.com/cart/gpu-cloud-servers-inr` 114857 B sha1 6ddc92cbb816
- `https://cyfuture.ai/pricing` 527214 B sha1 d77de111b702
- `https://www.tatacommunications.com/hubfs/library/documents/Tata%20Communications%20Vayu%20AI%20Cloud%20GPU%20as%20a%20Service.pdf` 340526 B sha1 3d6f3325be33
- `https://shakticloud.ai/pricing/` 302241 B sha1 1d918e7a021f
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-vm-cal.prod.json` 11182 B sha1 17c0e81274dd
- `https://accountframe.yotta.com/shakti-cloud/assets/pricing/shakti-cloud-baremetal-calc.prod.json` 14030 B sha1 faa4276b8dd3
- `https://docs.cloud.olakrutrim.com/basics/pricing/cpu-and-gpu.md` 1508 B sha1 f8e4c0633daf
- `https://www.olakrutrim.com/gpu-services` 47036 B sha1 b8c0c3d0c44c
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27centralindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 103827 B sha1 0f415e85a344
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27southindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 45454 B sha1 90373e39d681
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27westindia%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 125 B sha1 a4147d566ea9
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiawest%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26375 B sha1 f4c72afdfe06
- `https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27jioindiacentral%27%20and%20serviceName%20eq%20%27Virtual%20Machines%27%20and%20%28contains%28armSkuName%2C%27H100%27%29%20or%20contains%28armSkuName%2C%27H200%27%29%20or%20contains%28armSkuName%2C%27A100%27%29%20or%20contains%28armSkuName%2C%27MI300%27%29%20or%20contains%28armSkuName%2C%27T4%27%29%20or%20contains%28armSkuName%2C%27A10%27%29%20or%20contains%28armSkuName%2C%27L40%27%29%20or%20contains%28armSkuName%2C%27B200%27%29%20or%20contains%28armSkuName%2C%27GB200%27%29%20or%20contains%28armSkuName%2C%27V100%27%29%29` 26633 B sha1 9ed1a7837344
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Mumbai%29/Linux/index.json` 38137 B sha1 0f6187ecabe6
- `https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/Asia%20Pacific%20%28Hyderabad%29/Linux/index.json` 21560 B sha1 1bb8b662130c
- `https://api.ovh.com/1.0/order/catalog/public/cloud?ovhSubsidiary=IE` 8138162 B sha1 128685c0b858
- `https://nebius.com/prices` 300600 B sha1 3e156ee14b77
- `https://api.nebius.cloud/billing/v1alpha1/spot-price?pageSize=100` 3549 B sha1 7534b923cf23
- `https://api.verda.com/v1/instance-types` 213884 B sha1 42a20efece39
- `https://www.hyperstack.cloud/gpu-pricing` 341630 B sha1 7a0f583a6ce9

