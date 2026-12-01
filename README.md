# Xtra – Use Xtra, save extra

NEOMA Business School · MSc Fintech & DeFi · Final Group Project

Team:
- Namitha Tumakuru Harish – market research and problem
- Spandana Onteddu – strategy and competition
- Alfred Paul Daniel Jaya Paul – product and app development
- Moustapha Kaba – business model and finance

Live app: https://getxtra.streamlit.app/

## What Xtra does

Xtra lets anyone send money from any country, in any currency, to any country, in any
currency, and shows how much extra the family receives compared with banks and other
providers. In the full product, money moves as a regulated stablecoin on a blockchain,
with licensed partners handling money in and out.

The app has four tabs, all using one shared transfer route (sending country and currency,
receiving country and currency):

1. **Compare** – what the family receives with a bank, a money transfer company, a
   digital-only app and Xtra, using live exchange rates; local times, stock exchanges and
   the forex market for both countries.
2. **Send** – a full transfer form with the bank details each country needs (IBAN and
   SWIFT/BIC, IFSC, ABA routing number, sort code, CLABE, BSB and others) or a mobile
   wallet, with format and check-digit validation.
3. **Check** – every transfer on a tamper-evident ledger (chained SHA-256 fingerprints),
   receipts, total Xtra saved, a "Try to cheat" test and a CSV download.
4. **FX risk** – 90 days of rates for the chosen currency pair, volatility, risk level and
   the possible loss while money is in transit.

## Pricing

- Standard: 1.5% service fee + 0.5% exchange margin + $0.05 network fee (about 2% in total)
- Xtra Plus: €4.99/month, 0.5% service fee (about 1% in total) on up to €2,000 sent each month

## Files

| File | Purpose |
| --- | --- |
| `xtra_app.py` | The Streamlit app |
| `world_data.py` | Country data: currencies, time zones, stock exchange hours, bank-detail formats, IBAN lengths (must be in the same folder as `xtra_app.py`) |
| `requirements.txt` | Python libraries the app needs |

## How to run

Requires Python 3.10 or later.

```
pip install -r requirements.txt
streamlit run xtra_app.py
```

The app opens in the browser at http://localhost:8501. An internet connection is needed,
because exchange rates are fetched live.

## Data sources

- Live exchange rates: ExchangeRate-API open access (https://www.exchangerate-api.com), updated once a day
- Rate history for the FX risk tab: fawazahmed0 currency-api (https://github.com/fawazahmed0/exchange-api)
- Average provider costs: World Bank, Remittance Prices Worldwide (https://remittanceprices.worldbank.org)
- Country names, currencies and time zones: Unicode CLDR via the Babel library

## Note

This is an educational prototype. No real money is sent, all bank details are fictional,
and Xtra's own fee levels are sample values. Exchange rates are live.
