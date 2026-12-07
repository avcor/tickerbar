<p align="center">
  <img src="TickerBar/Assets.xcassets/AppIcon.appiconset/icon_256x256.png" width="128" height="128" alt="TickerBar icon">
</p>

<h1 align="center">TickerBar</h1>

<p align="center">A free macOS menu bar app for keeping an eye on stocks. No subscription and no paid tier.</p>

> **This is a fork of [TerrifiedBug/TickerBar](https://github.com/TerrifiedBug/TickerBar)** (v1.5.2) that adds live **spot gold (XAUUSD)** and fixes automatic refresh. See [What this fork changes](#what-this-fork-changes). Everything else works as in the original app.

<p align="center">
  <img width="302" height="251" alt="TickerBar watchlist" src="https://github.com/user-attachments/assets/3afd246a-989d-4378-bf8e-cedf30a174ff">
</p>

## What it does

TickerBar keeps the current price in your menu bar. Pin one stock, or let it rotate through the watchlist while closed markets are skipped.

Open the watchlist to see intraday charts, price alerts, portfolio holdings, and live pre-market, after-hours, or overnight prices when Yahoo provides them. You can search for tickers as you type and give them private display names if you would rather not show the real symbols in your menu bar.

The menu bar has a normal single-line layout and a compact two-line layout. Text size, percentage changes, refresh timing, rotation speed, and the dropdown background are all adjustable.

## What this fork changes

### Spot gold (XAUUSD)

Yahoo Finance only carries COMEX gold futures (`GC=F`), which usually trade $20–30 above the spot price that forex and CFD brokers quote. This fork adds an `XAUUSD` symbol priced like a broker quote:

- **Price:** the bid from Swissquote's public spot feed, the price MetaTrader-style broker terminals plot on their charts. When the feed shows several spread profiles, the tightest one is used.
- **Chart and daily change:** the intraday chart and previous close come from Yahoo's `GC=F`, shifted by the live spot–futures difference so they line up with the spot price. If Yahoo is unavailable, the app keeps the previous close it already has and builds the chart from its own spot readings.
- **Market hours:** a spot quote older than 10 minutes (weekends, the daily trading break) counts as a closed market, so refreshes slow down to the usual closed-market pace.
- **Adding it:** search for `gold`, `xau` or `XAUUSD` in the watchlist search; **Gold Spot (XAU/USD)** appears first.
- **Clicking it:** opens the [OANDA XAUUSD chart on TradingView](https://www.tradingview.com/symbols/XAUUSD/?exchange=OANDA) instead of Yahoo Finance.

### Faster refresh options

**Settings → Refresh interval** adds **10s** and **15s** options, alongside 30s, 1 min, 5 min and 15 min. Each refresh calls Yahoo Finance for every symbol in the watchlist, so the fastest options suit short watchlists. Yahoo may start refusing requests from very frequent polling.

### Automatic refresh fix

In v1.5.2, quotes could stop refreshing on their own and only update when the watchlist was opened. The app could end up with two copies of its quote service: the refresh timer ran on one, and the menu bar showed the other. The timer's copy was discarded after its first fetch. Both now use one shared instance (`StockService.shared`), so the menu bar refreshes at the interval set in Settings.

## Install

The Homebrew cask and release downloads below install the **original** TickerBar, not this fork. To run this fork, [build it yourself](#build-it-yourself). Don't install the cask or accept a Sparkle update over your build: either one replaces it with the original app.

### Original app (without the gold changes)

#### Homebrew

```bash
brew install --cask terrifiedbug/tap/tickerbar
```

Sparkle handles updates inside the app, or you can update through Homebrew:

```bash
brew upgrade --cask tickerbar
```

##### About tap trust

Homebrew 6 requires approval before it loads a non-official tap. The fully qualified install command above trusts only the TickerBar cask.

If you prefer to trust the entire TerrifiedBug tap:

```bash
brew tap terrifiedbug/tap
brew trust terrifiedbug/tap
brew install --cask tickerbar
```

Trusting the whole tap applies to every current and future formula, cask, and command in that repository. The package-specific install command is the narrower default. Homebrew explains the model in its [tap trust documentation](https://docs.brew.sh/Tap-Trust).

#### Manual download

1. Download `tickerbar.zip` from the [latest release](https://github.com/TerrifiedBug/tickerbar/releases/latest).
2. Unzip it and move `TickerBar.app` into Applications.
3. Open TickerBar from Applications.

#### First launch on macOS

The original TickerBar is signed with an Apple Developer ID certificate and notarized by Apple. It opens straight from Applications with no Gatekeeper prompt and no quarantine workaround.

## Build it yourself

You need Xcode 15 or newer and macOS 14 or newer.

```bash
git clone https://github.com/avcor/tickerbar.git
cd tickerbar
xcodebuild -project TickerBar.xcodeproj -scheme TickerBar -configuration Release -derivedDataPath build \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM="" build
```

The app will be at `build/Build/Products/Release/TickerBar.app`. These flags build without an Apple Developer account. To install the build, quit TickerBar, then copy it to Applications and sign it again:

```bash
killall TickerBar
rm -rf /Applications/TickerBar.app
cp -R build/Build/Products/Release/TickerBar.app /Applications/
codesign --force --deep --sign - /Applications/TickerBar.app
open -a TickerBar
```

The `codesign` step is required: the bundled Sparkle framework is signed by a different team, and the app crashes at launch without it. A self-built copy isn't notarized. If macOS blocks the first launch, right-click TickerBar in Applications and choose **Open**.

To turn off Sparkle's automatic update checks, which would replace this build with the original app:

```bash
defaults write com.tickerbar.app SUEnableAutomaticChecks -bool false
```

`TickerBar.xcodeproj` is the source of truth for the project. There is no project generator to run.

## Settings

Open the watchlist and click **Settings**. You can change:

- Quote refresh and stock rotation timing
- The pinned stock and compact menu bar layout
- Percentage changes, extended-hours prices, and menu bar text size
- The dropdown background and portfolio currency
- Launch at login and automatic update checks
- Portfolio backup and restore

## Disclaimer

TickerBar is not affiliated with or endorsed by Yahoo, Swissquote, OANDA or TradingView. It reads quote data from Yahoo Finance, and this fork also reads Swissquote's public spot gold feed, for personal use. Neither is an official API, and either may change or stop working without notice. Prices can be delayed or incomplete, so check the source before making a trade. Yahoo's terms govern your use of its data.

## License

TickerBar is released under the [MIT License](LICENSE). The original app is © 2026 TerrifiedBug; this fork's changes are released under the same license.
