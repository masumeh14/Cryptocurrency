# Cryptocurrency Price Viewer & Converter

A desktop application built with Python and Tkinter that fetches real-time cryptocurrency prices via the CoinGecko API and lets users convert between cryptocurrencies and Iranian Toman.

## Features

- **Real-Time Price Data** — retrieves live prices for popular cryptocurrencies from the CoinGecko API
- **Scrollable Price List** — displays all fetched prices in a scrollable window
- **Currency Conversion** — converts cryptocurrency values into Iranian Toman (and vice versa)
- **Simple Desktop GUI** — built entirely with Tkinter, no external GUI framework required

## Tech Stack

- **Python 3**
- **Tkinter** — built-in GUI toolkit for the desktop interface
- **Requests** — for sending HTTP requests to the CoinGecko API
- **CoinGecko API** — public API used as the source of real-time cryptocurrency prices

## Running the Project

Make sure the `requests` library is installed:
```bash
pip install requests
```

Then run:
```bash
python Cryptocurrency.py
```

## How It Works

1. The application sends a request to the CoinGecko API to fetch current prices for a list of cryptocurrencies.
2. Prices are parsed from the JSON response and displayed in a scrollable Tkinter window.
3. The user can enter an amount and convert it between a selected cryptocurrency and Iranian Toman using the current exchange rate.

## Notes

This was built as a personal practice project to work with external REST APIs, JSON parsing, and building simple GUI applications with Tkinter.
