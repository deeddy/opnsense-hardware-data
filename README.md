# OPNsense hardware dataset

**Cite:** HomeSwitches (2026), *OPNsense Hardware Dataset*. https://www.homeswitches.com/data/

An open dataset of OPNsense and pfSense hardware: 19 firewall boxes (CPU, Ethernet ports, port speed, network controller, fanless, max RAM, AES-NI), 29 network cards (speed, ports, interface, chipset, FreeBSD driver support) and 19 SFP+ modules (type, reach, connector, vendor coding).

Maintained at [homeswitches.com](https://www.homeswitches.com/), where the same data powers sortable comparison tables with daily prices.

> **These files are a dated snapshot and may be out of date.** The current dataset lives at **[homeswitches.com/data/](https://www.homeswitches.com/data/)**. Download the latest there, or call the CORS-enabled endpoints below. Each file in `data/` carries its export date in the filename so you always know how old your copy is.

## What's inside

| File | Rows | What it is |
|------|------|------------|
| [`data/opnsense-boxes-2026-11-28.csv`](data/opnsense-boxes-2026-11-28.csv) / [`.json`](data/opnsense-boxes-2026-11-28.json) | 19 | OPNsense / pfSense firewall boxes. |
| [`data/network-cards-2026-11-28.csv`](data/network-cards-2026-11-28.csv) / [`.json`](data/network-cards-2026-11-28.json) | 29 | Network cards (NICs). |
| [`data/sfp-modules-2026-11-28.csv`](data/sfp-modules-2026-11-28.csv) / [`.json`](data/sfp-modules-2026-11-28.json) | 19 | SFP+ modules and DAC cables. |

Prices are not included.

## Quick start

The files in `data/` are ready to use as-is. If you'd rather hit a live endpoint (CORS-enabled, cached, no key, no rate limit):

```bash
# JSON: { source, license, attribution, count, opnsense-boxes: [...] }
curl -s https://www.homeswitches.com/data/opnsense-boxes.json | jq '.["opnsense-boxes"][0]'

# Flat CSV
curl -s https://www.homeswitches.com/data/network-cards.csv
curl -s https://www.homeswitches.com/data/sfp-modules.csv
```

## Columns

Every file starts with `name` (brand + model), `brand` and `model`, and ends with `url` (the product's page on homeswitches.com). An empty cell means the value isn't published by the maker.

**`opnsense-boxes`**

| Column | Meaning |
|--------|---------|
| `cpu` | Processor. |
| `ethernet_ports` | Number of Ethernet ports. |
| `port_speed` | Fastest port speed: `1G`, `2.5G`, `10G SFP+`, or a mix. |
| `network_controller` | The NIC chip behind the ports. Intel chips have the most reliable FreeBSD drivers. |
| `fanless` | `Yes` if the box has no fan. |
| `cores` | CPU cores. |
| `max_ram` | Maximum supported memory. |
| `aes_ni` | `Yes` if the CPU has AES-NI (fast VPN encryption). |
| `idle_power` | Idle power draw, where published. |

**`network-cards`**

| Column | Meaning |
|--------|---------|
| `speed` | `2.5G`, `10GBASE-T`, `10G SFP+`, `10G SFP28` or `25G SFP28`. |
| `ports` | Number of ports. |
| `interface` | PCIe generation and lanes, or USB4 / Thunderbolt. |
| `chipset` | Controller chip. |
| `freebsd_opnsense_driver` | `Yes`, `Partial` or `No`: whether FreeBSD (and so OPNsense / pfSense) has a working driver. |

**`sfp-modules`**

| Column | Meaning |
|--------|---------|
| `type` | `DAC`, `SR optic` (multimode), `LR optic` (single-mode) or `RJ45 copper`. |
| `reach_length` | Maximum cable length or reach. |
| `connector` | Connector type. |
| `vendor_coding` | The switch vendor the module is coded for (`Cisco`, `Ubiquiti`, `Intel`...) or `Generic`. |
| `speed` | Link speed. |

## Methodology

- **Specifications** come from manufacturer spec sheets and product pages.
- **FreeBSD driver support** is rated per chipset. Check the current FreeBSD hardware notes for your exact card and firmware before you buy.
- Where a fact couldn't be confirmed, it's left out rather than guessed.
- The OpenWrt router table on homeswitches.com is not included: it comes from the OpenWrt Table of Hardware (CC BY-SA 4.0).

## Licence & attribution

Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); full text in [`LICENSE`](LICENSE).

- **You can:** copy, modify, redistribute and build on it, including commercially.
- **You must:** credit the source, e.g.
  ```
  OPNsense hardware data by homeswitches.com, CC BY 4.0
  ```

OPNsense, pfSense and FreeBSD do not endorse this project; see [`NOTICE`](NOTICE).

## Corrections

Found a wrong spec or a card whose driver status has changed? Open an issue, or use the contact form at [homeswitches.com](https://www.homeswitches.com/).
