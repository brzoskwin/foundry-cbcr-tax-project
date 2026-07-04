# CbCR + CIT Tax Rate Analysis

Small data pipeline that checks whether companies pay less tax than the
official (statutory) rate suggests - a common signal of profit shifting.

It pulls two public OECD datasets, cleans them, and joins them:

- Country-by-Country Reporting (CbCR) - profit and tax paid per country
- Corporate Income Tax (CIT) rates - the official tax rate per country

## How it works

```
ingest_cbcr.py         -> downloads CbCR data
ingest_tax_rates.py    -> downloads CIT tax rates
clean_cbcr.py           -> cleans + deduplicates CbCR (PySpark)
clean_tax_rates.py      -> cleans + deduplicates tax rates (PySpark)
transform_join.py       -> joins both, computes effective vs statutory rate
```

## Setup

Requires Python 3.10+ and Java 17 (PySpark needs it):

```bash
winget install EclipseAdoptium.Temurin.17.JDK
pip install -r requirements.txt
```

## Run it

```bash
python src/ingest_cbcr.py
python src/ingest_tax_rates.py
python src/clean_cbcr.py
python src/clean_tax_rates.py
python src/transform_join.py
```

## Example result

Biggest gaps between statutory and effective tax rate (2016-2021):

| Country | Year | Statutory rate | Effective rate | Gap |
|---|---|---|---|---|
| Argentina | 2017 | 35.0% | 5.9% | 29.1 |
| Chile | 2021 | 27.0% | 1.2% | 25.8 |
| Panama | 2021 | 25.0% | 0.6% | 24.4 |

A big gap means companies reporting profit in that country paid much
less tax than the local rate implies.

## Data sources

Both datasets come from [OECD](https://sdmx.oecd.org).

## Known issues

- A few years show a negative effective rate - likely tax refunds mixed
  into the data, not a bug in the code.
- CbCR only covers 2016-2021, so the final result is limited to that range.
