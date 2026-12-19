# The Business Owner's Perspective: Moat Tracker

<p align="left">
  <a href="https://www.amazon.co.jp/dp/B0HQ5FC5RV"><img src="https://img.shields.io/badge/Amazon%20Japan-Available%20Now-FF9900?style=for-the-badge&logo=amazon&logoColor=white" alt="Amazon Japan"></a>
  <a href="https://leanpub.com/beyond-the-random-walk"><img src="https://img.shields.io/badge/Leanpub-Complete%20Edition%20(v1.0.1)-2B7BB9?style=for-the-badge&logo=leanpub&logoColor=white" alt="Leanpub Complete Edition"></a>
</p>

> **English Edition Now Available — Complete Edition (v1.0.1 / 100% Complete)**  
> ***The Business Owner's Perspective: Beyond the Random Walk*** is now complete (including Chapter 4 and Epilogue) on [Leanpub](https://leanpub.com/beyond-the-random-walk)!  
> The original Japanese edition (*『ビジネスオーナーの視座』*) is also available on [Amazon.co.jp](https://www.amazon.co.jp/dp/B0HQ5FC5RV).  
> **Star / Watch this repository** to get notified about future tool updates, data refreshes, and new content!

[**[日本語版ドキュメントはこちら (README_ja.md)](README_ja.md)**]

Official Python companion script and financial dataset for ***THE BUSINESS OWNER'S PERSPECTIVE*** and ***The Business Owner's Perspective: Beyond the Random Walk***.

This tool extracts and visualizes long-term financial metrics (ROE, DOE, capital allocation) from Japan's Financial Services Agency (FSA) EDINET API (the Japanese counterpart to SEC EDGAR), plotting the trajectory and economic moat expansion of elite Japanese companies in state space.

> **Live Web Visualizer:** [100-Year Telemetry & Phase-Plane Dashcam](https://12ncapital.com/business-owners-perspective/) — Runs directly in your browser with no installation required (auto-loads the bundled synthetic CSV, and also supports loading local CSV files).

---

## Directory Structure

```text
business-owners-perspective/
├── appendix_moat_tracker.py   # Visualization script
├── requirements.txt           # Dependency list
├── LICENSE                    # MIT License
├── README.md                  # English documentation (this file)
├── README_ja.md               # Japanese documentation
├── data/                      # 16 elite Japanese companies' multi-year CSV cache
│   ├── moat_data_6857.csv     # Advantest
│   ├── moat_data_8035.csv     # Tokyo Electron
│   ├── moat_data_7011.csv     # Mitsubishi Heavy Industries
│   └── ... (16 tickers in total)
├── docs/                      # GitHub Pages site (telemetry viewer)
│   ├── index.html             # 100-Year Telemetry & Phase-Plane Dashcam
│   ├── .nojekyll              # Disable Jekyll processing on GitHub Pages
│   └── data/
│       └── telemetry.csv      # Default synthetic CSV data
└── output/                    # Generated outputs (HTML / GIF, contents gitignored)
```

---

## Quick Start (Offline Mode / No API Key Required)

Pre-cached financial data for the **16 companies** analyzed in the book is included in the `data/` directory. You can run and replicate the state-space animations immediately without issuing an EDINET API key.

### Requirements
* Python 3.10 or higher

### 1. Setup Environment

```bash
git clone https://github.com/12ncapital/business-owners-perspective.git
cd business-owners-perspective

# Create & activate virtual environment
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install requirements
pip install -r requirements.txt

```

### 2. Run Visualization

```bash
# Example: Focus on Advantest (6857)
python appendix_moat_tracker.py --focus 6857

```

Outputs will be saved directly into the `output/` directory:

* `output/moat_animation_6857_en.html` (Interactive dynamic plot)
* `output/moat_animation_6857_en.gif` (Time-series animation)

> **Language Options (`en` / `ja`):**  
> English (`en`) is the default display language and appends `_en` to output filenames. To render Japanese labels and original filenames without `_en` (matching the Japanese edition), pass `--lang ja` or set the `MOAT_LANG=ja` environment variable (precedence: `--lang` > `MOAT_LANG` > `en`). Cached CSV files in `data/` are UTF-8 encoded, language-independent, and shared across both modes (note: they retain original Japanese metadata from EDINET, so open them in a UTF-8 editor or via Excel's **Data > From Text/CSV** import rather than double-clicking on Windows to avoid character encoding issues).

---

## Advanced: Fetching New Tickers (EDINET API Key Required)

To analyze companies outside the pre-cached 16 tickers or fetch the latest annual reports, an EDINET API key (free) from Japan's FSA is required.

Pass your API key directly via CLI or set it as an environment variable:

```bash
# Direct argument
python appendix_moat_tracker.py --focus 7203 --api-key "YOUR_API_KEY"

# Or using environment variables
export EDINET_API_KEY="YOUR_API_KEY"      # macOS / Linux
$env:EDINET_API_KEY="YOUR_API_KEY"        # Windows PowerShell

python appendix_moat_tracker.py --focus 7203 --force-update

```

---

## Command-Line Arguments Reference

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `--focus` | string | `7011` | Stock ticker to highlight as the primary trajectory (e.g., 7011) |
| `--codes` | string | 16 tickers | Comma-separated tickers for state-space background cohort |
| `--api-key` | string | None | FSA EDINET API Key |
| `--force-update` | flag | off | Bypass local CSV cache and re-fetch from EDINET |
| `--datadir` | path | `data` | Directory for caching and reading financial data |
| `--outdir` | path | `output` | Directory for exported HTML and GIF files |
| `--no-gif` | flag | off | Skip GIF generation (HTML only) |
| `--no-html` | flag | off | Skip HTML generation (GIF only) |
| `--lang` | string | `en` | Display language (`en` or `ja`; overrides `MOAT_LANG`. English mode appends `_en` to output filenames) |

---

## Disclaimer

1. **Not Financial Advice**: The scripts, data, and analytical models provided in this repository are strictly for educational and informational purposes. Nothing herein constitutes investment advice or a solicitation to buy/sell any securities. All investment decisions are solely the responsibility of the individual investor.
2. **Data Accuracy**: Financial metrics are extracted programmatically from disclosure documents via the EDINET API. No warranty is made regarding the completeness, accuracy, or timeliness of the data.
3. **API Changes**: Future specification updates or deprecation by the FSA may affect script behavior. Maintenance or individual issue support is not guaranteed.
4. **Simulation & Visualization Tool**: The "100-Year Telemetry & Phase-Plane Dashcam" (`docs/index.html`) is an educational demonstration. While individual company parameters are based on EDINET disclosures available at the time the data was created, the 100-year trajectories (stock prices, FGI, clutch behavior, NAV, etc.) are synthetic data generated via randomized multifractal cascades and extrapolations of historical financials, not actual market data or investment performance. Both the bundled CSV file (`docs/data/telemetry.csv`) and the built-in demo data are also synthetic. Trading costs, taxes, liquidity constraints, and slippage are not accounted for, and the selection of companies and parameters may be subject to hindsight bias. Company names and tickers are for illustrative purposes only and do not constitute recommendations. All trademarks belong to their respective owners, and the author is not affiliated with or endorsed by any of the referenced companies.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.