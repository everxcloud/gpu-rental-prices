---
license: cc-by-4.0
language:
  - en
pretty_name: EverXCloud GPU Rental Price Report
tags:
  - gpu
  - cloud-computing
  - pricing
  - h100
  - b200
  - b300
  - rtx-pro-6000
  - ai-infrastructure
task_categories:
  - tabular-regression
size_categories:
  - n<1K
configs:
  - config_name: prices
    default: true
    data_files:
      - split: train
        path: data/gpu_rental_prices_2026_12.csv
  - config_name: summary
    data_files:
      - split: train
        path: data/summary_2026_12.csv
  - config_name: prices_2026_11
    data_files:
      - split: train
        path: data/gpu_rental_prices_2026_11.csv
  - config_name: summary_2026_11
    data_files:
      - split: train
        path: data/summary_2026_11.csv
  - config_name: prices_2026_10
    data_files:
      - split: train
        path: data/gpu_rental_prices_2026_10.csv
  - config_name: summary_2026_10
    data_files:
      - split: train
        path: data/summary_2026_10.csv
---

<p align="center">
  <a href="https://everxcloud.ai/?utm_source=github&utm_medium=social&utm_campaign=brand">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/brand/everxcloud-logo-on-dark.png">
      <img src="assets/brand/everxcloud-logo-on-light.png" alt="EverXCloud: Every GPU. One provider." width="420">
    </picture>
  </a>
</p>

# EverXCloud GPU Rental Price Report

**Latest edition: December 2026** (111 prices, 10 GPUs, 16 providers, read on 2026-12-11; 28 on-demand prices from Runpod, Lambda, CoreWeave, Nebius and Together AI re-read on 2026-12-21, none changed; 41 prices re-read on 2026-12-28, 12 changed). The default `prices` and `summary` configs load this edition; the November 2026 edition (108 prices, read on 2026-11-20) stays available as `prices_2026_11` and `summary_2026_11`, and the first reading (75 prices, read on 2026-10-26) as `prices_2026_10` and `summary_2026_10`.

**Change on 2026-12-27:** the `2026_11` files now hold the prices read on 2026-11-20, the same as the published November report. They held the 2026-10-26 reading before; those rows are unchanged under `2026_10`.

Public list prices for renting NVIDIA data center and consumer GPUs in the cloud, normalized to USD per GPU-hour. The December 2026 edition contains 111 prices for ten GPUs (H100 SXM, H100 PCIe, H200, B200, B300, A100 80GB, L40S, RTX PRO 6000, RTX 4090 and RTX 5090) across 16 cloud providers, read on 2026-12-11 from each provider's official pricing page. Every row records the provider, the GPU, the offer type, the price, the exact listing used and the source URL, so each figure can be traced and checked. A per-GPU summary gives the number of providers, minimum, median, maximum and spread for each offer type.

The dataset is published by EverXCloud Inc., a US-based GPU rental marketplace. It contains third-party public prices only; no EverXCloud prices are included.

- Report page: https://everxcloud.ai/en/reports/gpu-rental-price-report-2026-12
- Source CSV: https://everxcloud.ai/media/reports/everxcloud-gpu-rental-price-report-2026-12.csv
- Live index: https://everxcloud.ai/en/gpu-price-index
- EverXCloud live prices (not part of this dataset): [GPU rental prices](https://everxcloud.ai/en/pricing?utm_source=github&utm_medium=social&utm_campaign=prices_2612)
- Website: https://everxcloud.ai

**Rent one of these today (EverXCloud Premium, from the card pages, read 2026-12-31):** [H100 SXM 80GB from $6.51/hr](https://everxcloud.ai/en/gpu/h100-sxm-80gb?utm_source=github&utm_medium=social&utm_campaign=gpu-rental-prices) · [H200 141GB from $7.80/hr](https://everxcloud.ai/en/gpu/h200-141gb?utm_source=github&utm_medium=social&utm_campaign=gpu-rental-prices) · [A100 SXM 80GB from $1.58/hr](https://everxcloud.ai/en/gpu/a100-sxm-80gb?utm_source=github&utm_medium=social&utm_campaign=gpu-rental-prices) · [L40S 48GB from $1.08/hr](https://everxcloud.ai/en/gpu/l40s-48gb?utm_source=github&utm_medium=social&utm_campaign=gpu-rental-prices). New customers: top up $10, we add $5 of credit: $15 of GPU time, about 11 hours on an RTX PRO 6000 (96 GB). These EverXCloud prices are not part of the dataset below.

## Key findings (December 2026)

- The median on-demand H100 SXM price across 12 providers is $4.35 per GPU-hour, from $3.20 to $8.07: the most expensive listing costs 2.5× the cheapest.
- Spot, preemptible and community H100 SXM capacity has a median of $2.69 per GPU-hour across 5 providers, 38% below the on-demand median.
- The H200 carries a 15% premium over the H100 SXM at the median ($5.00 vs $4.35 on demand, 11 providers).
- On-demand B200 prices range from $7.00 to $14.38 per GPU-hour across 7 providers, with a median of $8.99.
- The B300 lists at a median of $10.75 per GPU-hour on demand across 6 providers, 20% above the B200 median; its spot and community median is $6.17 across 5 providers.
- The RTX PRO 6000 lists at a median of $2.19 per GPU-hour on demand across 8 providers, from $1.80 to $5.42.
- The A100 80GB shows the widest relative spread among data center GPUs: 3.9× between the cheapest ($1.09) and the most expensive ($4.24) on-demand listing, across 9 providers.
- AWS Capacity Blocks, a short-term reservation, list the H100 at $5.97, the B200 at $14.21 and the B300 at $16.15 per GPU-hour.

## On-demand summary, December 2026 (USD per GPU-hour)

| GPU | Providers | Min | Median | Max | Spread (max ÷ min) |
|---|---:|---:|---:|---:|---:|
| H100 SXM | 12 | 3.20 | 4.35 | 8.07 | 2.52× |
| H100 PCIe | 3 | 2.89 | 3.50 | 3.79 | 1.31× |
| H200 | 11 | 3.50 | 5.00 | 8.14 | 2.33× |
| B200 | 7 | 7.00 | 8.99 | 14.38 | 2.05× |
| B300 | 6 | 9.29 | 10.745 | 18.80 | 2.02× |
| A100 80GB | 9 | 1.09 | 1.49 | 4.24 | 3.89× |
| L40S | 6 | 0.97 | 1.56 | 3.30 | 3.40× |
| RTX PRO 6000 | 8 | 1.80 | 2.19 | 5.42 | 3.01× |
| RTX 4090 | 3 | 0.36 | 0.64 | 0.89 | 2.47× |
| RTX 5090 | 2 | 0.65 | 1.02 | 1.39 | 2.14× |

Spot, preemptible and community statistics, and the AWS Capacity Block prices, are in `data/summary_2026_12.csv`.

## Files

| File | Description |
|---|---|
| `data/gpu_rental_prices_2026_12.csv` | December 2026: 111 price rows, one per provider, GPU and offer type. Byte-identical to the CSV published with the report. |
| `data/gpu_rental_prices_2026_12.json` | The same 111 rows as a JSON array, with prices as numbers. |
| `data/summary_2026_12.csv` | Statistics per GPU and offer type, computed from the December price rows. |
| `data/*_2026_11.*` | November 2026 edition (108 rows, read on 2026-11-20). The price CSV is byte-identical to the one published with the November report. |
| `data/*_2026_10.*` | First reading (75 rows, read on 2026-10-26), kept unchanged. |
| `scripts/check.py` | Integrity check (Python standard library only) of every edition: columns, values, JSON and summary consistency. |
| `scripts/refresh.py` | Monthly refresher: re-reads each provider's pricing page and writes the next edition (standard library only). |
| `CITATION.cff` | Citation metadata. |
| `LICENSE` | Creative Commons Attribution 4.0 International legal code. |

## Column dictionary

### `gpu_rental_prices_YYYY_MM.csv` / `.json`

| Column | Type | Description |
|---|---|---|
| `provider` | string | Cloud provider name. |
| `gpu` | string | GPU model: `H100 SXM`, `H100 PCIe`, `H200`, `B200`, `B300`, `A100 80GB`, `L40S`, `RTX PRO 6000`, `RTX 4090` or `RTX 5090` (`B300` and `RTX PRO 6000` from November 2026). |
| `offer` | string | Offer type: `on-demand`; `spot-community` (spot, preemptible or community capacity); `reserved-capacity-block` (short-term reservation, AWS Capacity Blocks only). |
| `price_usd_per_gpu_hour` | number | Public list price in USD per GPU-hour, excluding tax. |
| `listing` | string | The listing the price was taken from, including the per-GPU conversion when the provider prices a multi-GPU instance (for example `8x instance $49.24 / 8`). |
| `source_url` | string | Official pricing page the price was read from. |
| `retrieved` | date | Date the price was read (`2026-12-11` in the December 2026 edition). |

### `summary_YYYY_MM.csv`

| Column | Type | Description |
|---|---|---|
| `gpu` | string | GPU model. |
| `offer` | string | Offer type (same values as above). |
| `providers` | integer | Number of providers with a price for this GPU and offer type (one price per provider). |
| `min_usd_per_gpu_hour` | number | Lowest price. |
| `median_usd_per_gpu_hour` | number | Median price (mean of the two middle values when the count is even). |
| `max_usd_per_gpu_hour` | number | Highest price. |
| `spread_max_over_min` | number | Highest price divided by lowest price, rounded to three decimals. |

## Methodology

- On 2026-12-21, the on-demand prices of Runpod, Lambda, CoreWeave, Nebius and Together AI were read again on their official pricing pages; all 28 matched the December edition, so only their `retrieved` date changed.
- On 2026-12-28, `scripts/refresh.py` read 41 of the 111 rows again on the official pricing pages; 12 changed, mostly Verda (DataCrunch), whose on-demand and spot prices fell (A100 80GB on-demand 2.584 to 2.067, L40S 1.958 to 1.49, B200 10.44 to 9.405) while H200 on-demand rose (7.402 to 7.976); each change was checked against the price in the page's structured data. The 70 rows the script could not read keep their earlier value and `retrieved` date. The CoreWeave RTX PRO 6000 row was not updated because the 2026-12-21 read showed a different configuration ($4.90) than the listed Server Edition high-memory node, and spot rows were not re-read.
- Prices were read on each edition's retrieval date (2026-10-26 for the first reading, 2026-11-20 for November 2026, 2026-12-11 for December 2026) on each provider's official public pricing page, in USD per GPU-hour, excluding tax. No price was estimated, negotiated or taken from a third-party aggregator.
- One price per provider, GPU and offer type. When a provider lists several configurations for the same GPU, the lowest listed price was kept, and the listing is recorded in the data.
- Multi-GPU instances are converted to a per-GPU price by dividing the instance price by the number of GPUs (for example CoreWeave and AWS 8-GPU instances).
- On-demand and spot, preemptible or community prices are reported separately. AWS prices are Capacity Block rates, a short-term reservation, and are not included in the on-demand statistics.
- Providers whose pricing page could not be read, showed prices only after sign-in or on request, or did not map prices to GPUs unambiguously were left out: Vast.ai, Crusoe, Vultr, TensorDock, Fluidstack, Genesis Cloud, Google Cloud, Microsoft Azure, Voltage Park, Cudo Compute, Scaleway, Paperspace and SF Compute.
- List prices change often. The data reflects the retrieval date only and does not capture discounts, committed-use contracts or regional variation beyond what each listing states.

## Providers and sources

| Provider | Pricing page |
|---|---|
| AWS | https://aws.amazon.com/ec2/capacityblocks/pricing/ |
| CloudRift | https://www.cloudrift.ai/gpu-rentals |
| CoreWeave | https://www.coreweave.com/pricing |
| DigitalOcean | https://www.digitalocean.com/pricing/gpu-droplets |
| Hyperstack | https://www.hyperstack.cloud/gpu-pricing |
| JarvisLabs | https://jarvislabs.ai/pricing |
| Lambda | https://lambda.com/pricing |
| Lium | https://lium.io/gpu/rtx-4090 |
| Massed Compute | https://vm.massedcompute.com/pricing |
| Nebius | https://nebius.com/prices |
| Oblivus | https://www.oblivus.com/pricing/ |
| Runpod | https://www.runpod.io/pricing |
| Salad | https://salad.com/pricing |
| Thunder Compute | https://www.thundercompute.com/pricing |
| Together AI | https://www.together.ai/pricing |
| Verda (DataCrunch) | https://verda.com/pricing |

## Usage

```python
from datasets import load_dataset

prices = load_dataset("everxcloud/gpu-rental-prices", "prices", split="train")
summary = load_dataset("everxcloud/gpu-rental-prices", "summary", split="train")
```

```python
import pandas as pd

prices = pd.read_csv("data/gpu_rental_prices_2026_12.csv")
prices[prices.offer == "on-demand"].groupby("gpu").price_usd_per_gpu_hour.median()
```

Run `python3 scripts/check.py` to verify the files.

## Update cadence

Monthly. Each edition is published as new dated files (`*_YYYY_MM.csv`); earlier editions are kept unchanged.

On the 1st of each month at 06:00 UTC, the [`Monthly price refresh`](.github/workflows/monthly-refresh.yml) workflow re-reads every source URL with `scripts/refresh.py`, writes the new edition (price CSV, JSON and summary), runs `scripts/check.py` and opens a pull request. Nothing is published automatically: a maintainer checks the pull request before merging. Its description lists:

- every price that changed, with the previous value and the change in percent (changes above 50% are flagged);
- every unreadable row, with the reason. The refresher never guesses a price: when a page cannot be fetched or a price cannot be located unambiguously, the row keeps its previous price, listing and `retrieved` date, so `retrieved` always shows when a value was last read.

To preview a refresh locally (network access, Python 3.10+ standard library only):

```bash
python3 scripts/refresh.py                       # print the report, write nothing
python3 scripts/refresh.py --write --edition 2027_01
python3 -m unittest discover -s tests            # offline tests
```

## How to cite

Suggested citation: "Source: EverXCloud GPU Rental Price Report, December 2026", with a link to https://everxcloud.ai/en/reports/gpu-rental-price-report-2026-12.

```bibtex
@misc{everxcloud_gpu_rental_price_report_2026_12,
  author       = {{EverXCloud Inc.}},
  title        = {GPU Rental Price Report, December 2026},
  year         = {2026},
  month        = dec,
  version      = {2026.12},
  howpublished = {\url{https://everxcloud.ai/en/reports/gpu-rental-price-report-2026-12}},
  note         = {Prices retrieved 2026-12-11. Licensed under CC BY 4.0}
}
```

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose, including commercial use, provided you give appropriate credit. See `LICENSE` and https://creativecommons.org/licenses/by/4.0/.

Provider names and trademarks belong to their respective owners. Prices are public list prices as displayed on the retrieval date and may have changed since.
