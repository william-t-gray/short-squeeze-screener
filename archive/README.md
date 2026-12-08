# Archive: Internship Work Leading to the Screener

This folder holds the working files from my Summer 2025 IST 495 research internship at Penn State, where I built the short-squeeze screener in the root of this repo. They are kept as-is to show how the project evolved, not as polished code. API keys have been replaced with placeholders (`YOUR_FINVIZ_API_KEY`, `YOUR_NEWSAPI_KEY`), and some scripts reference local files (alert sound, icon) that are not included.

## Contents

| Folder | What it is |
|---|---|
| `java-screener/` | My first version: a Java Swing screener using the Model-View-Controller pattern. `FinvizScraper` uses jsoup to scrape a ticker's Finviz snapshot table; `Demo.java` launches the UI. jsoup 1.20.1 is in `lib/`. |
| `python-mvc-prototype/` | The Python rewrite of the same MVC design, plus `News_Catalyst_AI.py`, an early pass at scraping ticker news and scoring it with TF-IDF + a random forest. |
| `news-alert-ml/` | A background news monitor: pulls the Finviz Elite news feed during market hours, classifies headlines with a trained sentiment model, and fires Windows desktop alerts for likely catalysts. The `*_source.py` scripts built the positive / neutral / negative labeled training set. `early-classifiers/` shows the first sentiment classifiers (NewsAPI + TextBlob). `data/` has the labeled sample set, a sample of flagged-article output, and my daily research notes on squeeze tickers. |
| `data-collection/` | Scheduled loggers that captured Finviz screener metrics and options-chain data (via yfinance) for a watchlist of small caps over the summer. `Logger.bat` runs the Finviz logger from Windows Task Scheduler. |
| `analysis/` | Excel workbooks used to analyze the logged data: RSI tables, relative-volume averages, options data, and the short-interest prediction template where the target / stop-loss formula was developed. `mysql/` holds the same data loaded into MySQL. |
| `diagrams/` | Project planning and design diagrams: Gantt and PERT charts, the ML / AI pipeline flow, and the original and revised screener architecture. Open them with [diagrams.net](https://app.diagrams.net). |

## How it led to the final project

1. **Java prototype:** scraped single tickers and displayed them in a Swing UI.
2. **Python rewrite:** same MVC structure, easier access to data and ML libraries.
3. **Data collection:** daily logging of short-interest, float, RSI, volume, and options data, then analyzed in Excel and MySQL to derive the target / stop-loss formula.
4. **News sentiment:** labeled ~800 headlines, trained a TF-IDF + random forest classifier, and ran it live as a desktop alert tool.
5. **Final screener** (repo root): combines the live Finviz Elite screener, the sentiment model, and the formula into one app.
