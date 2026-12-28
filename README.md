# US–Canada economic dashboard

A single-page dashboard comparing the United States and Canada on CPI inflation, policy interest rates, money supply, real and nominal GDP (with the last eight quarters and annualized growth), unemployment and population, with history charts for CPI and policy rates since 2000. It also tracks the USD/CAD exchange rate (since 2000) and the bitcoin (since 2015) and Ethereum (since 2016) prices in US dollars on log scales, with daily closes for the last year. Styled in maroon and Princeton orange.

## How it works

`refresh_data.py` (Python 3, standard library only, no API keys) pulls the latest readings and writes:

- `data.json`: every series and latest reading the page shows
- `index.html`: `template.html` with `data.json` inlined, ready to open or host as a static page

```
python3 refresh_data.py            # writes into this folder
python3 refresh_data.py out/       # or into another folder
```

If one source fails, its previous value from `data.json` is kept and the failure is listed under `warnings`, so an outage never blanks the page.

The page also asks Coinbase for the current USD/CAD rate and the bitcoin and Ethereum prices when it opens, and every minute while it is in view. If that request fails, the last daily close is shown instead. The charts always use daily closes.

`.github/workflows/refresh.yml` runs the script every day and commits the new data, so a site deployed from this repository stays up to date.

To change the look, edit `template.html` (not `index.html`, which is regenerated).

## Sources

| Measure | United States (FRED) | Canada |
|---|---|---|
| CPI, % y/y | CPIAUCSL | Bank of Canada Valet V41690973 (StatCan total CPI) |
| Policy rate | DFEDTARU / DFEDTARL (DFEDTAR before Dec 2008) | Valet V39079; before Apr 2009, Bank Rate V122530 − 0.25 |
| Money supply | M2SL | Valet V41552801 (M2++), V41552796 (M2) |
| Real GDP | GDPC1 | StatCan v62305752, table 36-10-0104 |
| Nominal GDP | GDP | StatCan v62305783, table 36-10-0104 |
| Unemployment | UNRATE | StatCan v2062815, table 14-10-0287 |
| Population | POPTHM | StatCan table 17-10-0009 (v1), CSV download |

| Market | Source |
|---|---|
| USD/CAD | Bank of Canada Valet FXUSDCAD (daily average, 2017 on); FRED DEXCAUS (Fed H.10 noon rate) before 2017 |
| Bitcoin, USD | FRED CBBTCUSD (Coinbase daily close) |
| Ethereum, USD | FRED CBETHUSD (Coinbase daily close) |
| Live USD/CAD, bitcoin and Ethereum | Coinbase public API (`/v2/exchange-rates`, `/v2/prices/BTC-USD/spot`, `/v2/prices/ETH-USD/spot`), fetched in the browser |

Notes: FRED drops requests with unfamiliar User-Agent strings, so the script sends a curl-style agent. StatCan's WDS API sometimes answers "product not released yet" for some vectors, which is why population comes from the table CSV.
