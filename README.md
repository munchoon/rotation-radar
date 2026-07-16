# Stock Rotation Radar

A single-file, browser-based **Relative Rotation Graph (RRG)** for tracking US sector, industry-group, and stock rotation — plotting relative strength against relative momentum versus a benchmark of your choice.

It helps investor to
- Identify Sectors: Finds which industries are attracting "smart money" right now.
- Optimize Entries: Times trades by buying assets just as they move from Improving to Leading.
- Manage Risk: Trims positions in sectors that are dropping from Leading into Weakening

![Rotation Radar screenshot](rotation-radar-screenshot.png)

*(the rotation map component, shown with the default 11-sector universe vs. SPY — full app also includes universe/benchmark controls, a sortable rankings table, and a replay bar)*

## What it does

- Plots **RS-Ratio** (relative strength vs. benchmark) against **RS-Momentum** (the trend in that relative strength) for a universe of tickers, on the classic four-quadrant rotation chart: **Leading → Weakening → Lagging → Improving**, typically rotating clockwise.
- Built-in universes: 11 SPDR sector ETFs, 10 industry-group ETFs (semiconductors, software, biotech, regional banks, homebuilders, etc.), an AI infrastructure & semis basket, or fully custom tickers — extras can be appended to any preset.
- Configurable benchmark (SPY / QQQ / DIA / IWM / custom), lookback window (20 / 60 / 120 / 252 trading days), trail length, and a "sweet spot" window that flags names just turning from Improving into Leading.
- Scrub bar + animated replay to step back through history and watch the rotation unfold over time.
- Sortable rankings table; click a chart point or table row to isolate a single name's trail.
- No build step, no install, no dependencies — it's one `.html` file.

## Quick start

This is a static, self-contained page — there's no server and no build process.
Open the `.html` file in this repo directly in any modern browser.

## Data source, and an important caveat

Daily price data is fetched **client-side**, directly from Yahoo Finance's public chart endpoint, at the moment the page loads. There is no backend, database, or API key.

**Running the file outside that environment (e.g. plain GitHub Pages) may hit a browser CORS error**, since Yahoo's endpoint has a history of not reliably sending `Access-Control-Allow-Origin` headers for arbitrary third-party origins. Open the browser console after loading the page to check.

If you do hit a CORS error, options include:
- Routing the fetch through a small CORS-forwarding proxy (e.g. a Cloudflare Worker or Vercel edge function that re-serves Yahoo's response with permissive CORS headers)
- Swapping in a market-data API that explicitly supports browser-side CORS
- Fetching server-side instead (a small serverless function, or any lightweight backend) and having the page call that instead of Yahoo directly

Separately, the tool also uses a small persistent-storage API (`window.storage`) to remember your last-used settings between visits. Swap in `localStorage` if you'd like that behavior back on a standalone deployment.

## Methodology

- **RS-Ratio**: natural log of (price ÷ benchmark price), lightly smoothed, converted to a rolling z-score over the lookback window, then re-centered at 100. Above 100 = outperforming the benchmark over that window; below 100 = underperforming.
- **RS-Momentum**: the change in RS-Ratio over roughly a third of the lookback window, also z-scored and centered at 100. Above 100 = the relative trend is accelerating; below 100 = decelerating. Momentum typically turns before RS-Ratio does.
- **Quadrants**: Leading (both ≥100) → Weakening (Ratio≥100, Momentum<100) → Lagging (both <100) → Improving (Ratio<100, Momentum≥100) → back to Leading.

## How to Actually Use Rotation Relative Graph (RRG) in Practice
The RRG is an analytical tool, not a buy/sell signal generator. Here is how investors practically incorporate it into their process:

- Identifying Sector Rotation Early
  
The most common use is spotting sectors that are moving from Improving to Leading, the early phase of a sector taking market leadership. At this point, the sector is still underperforming the benchmark (X < 100) but its momentum is strong and building (Y > 100 and rising). Investors who act on this signal before the sector crosses into Leading can position ahead of the crowd.

- Avoiding Deteriorating Sectors

Sectors in the Weakening quadrant with long tails pointing toward Lagging are sending a clear message: relative outperformance is eroding. Even if the sector’s absolute price is not falling, it is losing ground to the broader market. For investors who benchmark their returns against the index, holding a Weakening sector with deteriorating tails is a drag.

- Confirming Sector Themes

When a macro or thematic view aligns with an RRG signal, for example, a positive outlook on Banking coinciding with Banking sitting in the Leading quadrant with a tail pointing away from centre, the RRG provides technical confirmation of a fundamental thesis. The two together are more conviction than either alone.


Used correctly, the RRG is a filter and a confirmation tool, most powerful when combined with fundamental sector research and broader market context rather than used as a standalone system.

## Credits

This is an independent, from-scratch statistical implementation of the JdK RS-Ratio / RS-Momentum concept popularized by Julius de Kempenaer for Relative Rotation Graphs — not a reproduction of any vendor's exact proprietary smoothing constants (which aren't publicly published). Different platforms will show slightly different numbers for the same symbol; the qualitative picture — who's leading, who's turning — should generally agree. A full formula walkthrough is in the "How this is calculated" panel inside the tool itself.

## 🤝 Contributing & Feedback

Spot a glitch in the data stream? Have an idea to make the sector rotation visual even sharper? 

Contributions, bug reports, and feature requests are highly encouraged! 
* **Report Errors:** If any error arised, please open an **Issue**.
* **Suggest Enhancements:** Feel free to fork the repository, make your tweaks, and submit a **Pull Request**. 

Let's build a better market tracking tool together!

## Donations
If you would like to support this project:

- Bitcoin: 3EommEfdK72ty7he8wVxm3aQMBRWEnCZ6z 
- Buy me a coffee: ['https://www.buymeacoffee.com/munchoon']

## License

This project is open-source and available under the **MIT License**. See the [LICENSE](LICENSE) file in this repository for full details.

## Disclaimer

A technical/statistical visualization tool built on public price data. Not investment advice, and not a recommendation to buy or sell anything.
