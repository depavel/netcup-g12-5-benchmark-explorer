# Netcup G12.5 Benchmark Explorer

Open-source interactive dashboard for the Netcup G12.5 root server and VPS lineup. Filter plans by RAM, sort by price or benchmark values, compare Geekbench 6 / FIO 4K IOPS / CPU steal, and calculate gross prices for five VAT cases:

- Germany 19%
- Austria 20%
- Poland 23%
- EU B2B reverse charge 0% (valid VAT ID required)
- Non-EU 0%

## Live versions

- Deutsch: https://netcup-g12-toolkit.netcupgutscheine-uptime.workers.dev/
- English: https://netcup-g12-toolkit.netcupgutscheine-uptime.workers.dev/en/

## Data and methodology

Benchmark values are snapshots from independent YABS runs on AMD EPYC 9645/9655 hardware (October 2026). Prices are net monthly EUR from the public plan catalog; gross prices follow Netcup's ceiling rounding to the cent. The dashboard is a static single-page app with no backend and no tracking.

Full plan pages, VAT calculator, latency tester and current voucher status: https://netcupgutscheine.com/en/tools

## Local preview

```bash
python3 -m http.server 8000 --directory site
```

The site is plain HTML/CSS/JS (`site/index.html`, `site/en/index.html`) and can be deployed to any static host.

## Disclosure

Independent community and affiliate project. Not officially operated by netcup GmbH. Prices, benchmarks and availability are provided without guarantee; the Netcup cart is authoritative.
