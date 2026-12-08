# Short Squeeze Screener

A desktop app that scans small-cap stocks for short-squeeze setups. It pulls live screener data and news from Finviz Elite, scores each stock against a set of squeeze criteria, runs the related headlines through a sentiment model I trained, and gives a price target and stop-loss for each candidate.

I built this during my Summer 2025 research internship (IST 495) at Penn State. The `archive/` folder has the earlier versions and the research behind it.

This is a research project, not financial advice. The target and stop-loss formula came out of a summer of logged data and was never backtested.

## What it does

- Pulls stocks priced under $20 with a float under 20M shares from the Finviz Elite screener export
- Scores each one on four checks and splits them into Prime (4/4) and Subprime (3/4) setups
- Matches each ticker to its latest headline and classifies it as positive, neutral, or negative with a confidence score
- Calculates a target and stop-loss from weekly volatility and 14-day RSI
- Shows everything in a Tkinter window, color-coded by setup, with a 5-day price chart for any ticker
- Has a Breaking News tab listing headlines the model rates positive with at least 60% confidence
- Logs each Prime setup to `data/prime_log.csv`, once per ticker per day

## How the scoring works

Finviz pre-filters to price under $20 and float under 20M. Each stock then gets one point for each of these:

| Check | Threshold |
|---|---|
| Price | $2 to $20 |
| Change from previous close | +10% or more |
| Relative volume | 5.0 or more |
| Short float | 5% or more |

Target and stop-loss use weekly volatility (%) and RSI(14):

```
Target = 0.7 × Volatility + 0.03 × (70 − RSI)
Stop   = −(0.3 × Volatility − 0.02 × (RSI − 50))
```

## Sentiment model

Headlines are vectorized with TF-IDF and classified with a scikit-learn random forest. The training set is about 800 headlines I labeled by hand (`data/labeled_data.csv`). The first time the app runs, it trains the model and saves it to `model/`. After that it loads the saved copy.

## Setup

You need Python 3.10 or newer and a Finviz Elite subscription for the API token.

```
git clone https://github.com/william-t-gray/short-squeeze-screener.git
cd short-squeeze-screener
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Put your Finviz Elite token in `core/finviz_api.py` (the `FINVIZ_API_KEY` line near the top), then run:

```
python main.py
```

Run it from the repo root, since the model and data paths are relative. The GUI uses Tkinter, which ships with most Python installs. On Linux you may need `sudo apt-get install python3-tk` (Debian/Ubuntu) or `sudo dnf install python3-tkinter` (Fedora).

If the news tab comes up empty, check that `MODEL_PATH`, `VECTORIZER_PATH`, and `LABELED_DATA_PATH` in `core/sentiment.py` point to the right files.

## Project layout

```
core/
  filters.py        scoring, Prime/Subprime grouping, target and stop
  finviz_api.py     Finviz Elite screener and news requests
  sentiment.py      model training, loading, and classification
controller/
  controller.py     connects the data, model, and UI; logs Prime setups
ui/
  view.py           Tkinter window, news tab, charts
data/
  labeled_data.csv  hand-labeled training headlines
tests/
  test_filters.py
archive/            earlier versions and research from the internship
main.py
requirements.txt
```

## Project history

The app went through a Java version, a Python prototype, and a standalone news-alert tool before it became this. Along the way I logged screener and options data every day and worked out the formula in Excel and MySQL. That work, plus the planning diagrams, is in [archive/](archive/README.md).

## Author

William Gray · [william-t-gray.github.io](https://william-t-gray.github.io)
