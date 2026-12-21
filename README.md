# Iran's oil, gas and cargo by sea and by land, 2000 to 2026

This project looks at Iran's trade from the outside, using only public data. It asks:

- How much oil and gas does Iran have to export, and how much do its buyers report importing?
- Who trades with Iran, and how much of that trade goes over land rather than by sea?
- Which ships call at Iranian ports, how big are they, and where do they go next?
- What changed in 2026, when the Strait of Hormuz was declared closed?

Project page: `research/iran-shipping.html` on the portfolio site.

## Scope

- **Commercial shipping and published aggregates only.** No naval or other military vessels are tracked.
- **Descriptive, not proof.** Mirror trade and AIS both miss what is not declared or not broadcast. The notebook states these limits next to each result.

## Main results

| Result | Value |
|---|---|
| Crude available for export (EIA), 2017 / 2020 / 2025 | 3.01 / 1.14 / 2.84 million barrels a day |
| Crude imports from Iran reported by buyers, 2017 / 2019 / 2021 to 2025 | 2.23 / 0.57 / under 0.02 million barrels a day |
| Share of reported imports from Iran that came from its 7 land neighbors, 2000 / 2024 / 2025 | 4% / 47% / 39% |
| Gas exports, all by pipeline, 2022 / 2025 | 19.3 / 15.7 billion cubic meters |
| Port visits in Iran seen in AIS, 2012 to Dec 2026 | 205,490 by 7,112 ship identities |
| Cargo ships leaving Iran whose next call was in the UAE, 2019 to 2026 | 68% |
| Tankers calling at Iran visible in AIS each year, 2012 to 2018 / 2019 to 2026 | 49 to 86 / 7 to 14 |
| Ships crossing the Strait of Hormuz per day, 2025 / March 2026 | 86 / 3.2 |
| Calls at Iran's Caspian ports per month, Mar 2025 to Feb 2026 / Jul to Oct 2026 | 36 / 88 to 106 |

## Data

| Data | Source | Access |
|---|---|---|
| Oil and gas production, use and exports | US EIA international energy data, bulk file `INTL.zip` | Public, no account |
| Trade reported by Iran's partners | UN Comtrade public API (HS 2709 crude oil, and all goods) | Public, no account; has a daily call quota |
| Port visits and ship identities | Global Fishing Watch API v3 | Free token for non-commercial use |
| Strait of Hormuz transits | IMF PortWatch chokepoints data | Public, no account |
| Countries | Natural Earth 1:50m admin 0 countries | Public domain |

## Run it

1. `pip install -r requirements.txt`
2. Get a free API token from https://globalfishingwatch.org/our-apis/ and save it as `.secrets/gfw_token.txt`, three folders above the notebook (`../../../.secrets/gfw_token.txt`). The notebook reads it from there; never commit it.
3. Run `iran_shipping.ipynb` from top to bottom.

All downloads are cached in `data/raw/`, so a stopped run picks up where it left off. The first run takes a few hours, mostly for Comtrade's quota waits and the worldwide port visits of about 7,000 ships.

## Outputs

- `outputs/eia_iran_oil_gas.csv`: EIA series for Iran, 2000 to 2025.
- `outputs/comtrade_mirror.csv`: every partner-reported trade row used.
- `outputs/crude_reported_vs_available.csv` and `outputs/crude_buyers_kbd.csv`: the crude oil comparison.
- `outputs/trade_totals.csv` and `outputs/land_vs_overseas.csv`: all-goods trade and the land share.
- `outputs/iran_port_visits_by_year.csv`: visits, ships and gross tonnage by year and ship type.
- `outputs/iran_stays.csv`: every stay in Iran with the previous and next foreign call.
- `outputs/next_call_by_country.csv` and `outputs/previous_call_by_country.csv`: those calls summed by country.
- `outputs/hormuz_monthly.csv` and `outputs/iran_calls_monthly_2025_2026.csv`: the 2026 comparison.
- `outputs/fig_*.png`: charts. The interactive map is saved to the site's `maps/iran-routes.html`.
