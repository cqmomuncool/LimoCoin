# 🪙 Limocoin Market

A stock-trading simulation game that uses play money called **limocoins**. Start with 10,000 limocoins, buy and sell seven real stocks, and watch prices move on real news headlines.

## How it works

- Prices start from a real snapshot of Dec 7–8, 2026 (approximate).
- Headlines tagged **REAL** are paraphrased from news coverage of those days. Headlines tagged **SIM** are made-up what-ifs.
- Each headline nudges the matching stocks over the next few ticks, on top of random market noise.
- A market clock in the top right shows in-game Eastern time. Each tick is 10 minutes, a trading day runs 9:30 AM to 4:00 PM, weekends are skipped, and the game starts on Tue, Dec 8, 2026.
- Everything after the snapshot is simulated. The page does not fetch live data.
- Progress saves in your browser (localStorage).

Play money only. Not financial advice.

## Run it

Open `index.html` in a browser. There is no build step and no dependencies.

## Publish it with GitHub Pages

1. Create a new **public** repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to **Deploy from a branch**, pick your `main` branch and the `/ (root)` folder, then save.
3. Wait a few minutes. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

## Customize it

Everything lives in the `<script>` at the bottom of `index.html`:

- `START` is the starting balance.
- `S` is the list of stocks: ticker, name, starting price `p`, and `b`, how strongly the stock reacts to market-wide moves.
- `N` is the news deck. Each entry is `[kind, tickers, impact %, headline]`. Use `"R"` for real or `"S"` for simulated, a comma-separated list of tickers (or `"*"` for the whole market), and a positive or negative impact.
