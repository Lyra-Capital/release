<p align="center">
  <img src="assets/lyra-icon.png" alt="" width="96" height="96">
</p>

<h1 align="center">Lyra Capital</h1>

<p align="center">The quant desk that runs on your computer.</p>

Lyra is a desktop app for building, testing and running systematic trading strategies. You build strategies from blocks or write them in Python, test them walk-forward on data they have never seen, combine them into portfolios and run them on a paper account or on MetaTrader 5. Studio, backtests, charts, data and live trading all run on your own machine, with or without an account.

**[Download Lyra](../../releases)** for Windows, macOS or Linux.

## What's inside

- **Studio**: strategies, indicators, overlays, metrics, weighting modes and data sources, built from blocks or written in Python. The AI agent writes and fixes them for you, and Genetics searches for new trading rules by genetic programming.
- **View**: charts with indicators, drawing tools and bar-by-bar replay; order flow (footprint, liquidity map, market book); real-time prices from your Finnhub or dxFeed account. Earnings, news and your own data appear as events on the time axis.
- **Streams**: backtests and their out-of-sample results, strategy by strategy, with an export to Excel or CSV.
- **Projects**: several strategies combined into one portfolio, weighted the way you choose (equal weight, inverse covariance, HRP, risk parity, Kelly, Black–Litterman and others).
- **Live**: strategies and projects running on a paper account or on MetaTrader 5, with a kill switch for a strategy, an asset class or the whole account.
- **Data**: prices and everything your strategies read besides them (earnings, financial statements, news, macro series, policy rates), kept up to date, plus your own files.
- **Community**: the marketplace, messages and feedback, with your Lyra Capital account. The marketplace opens after the beta.

## Download

Open the **[releases page](../../releases)**. The newest version is at the top: under **Assets**, download the file for your system.

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | the `.exe` file, `Lyra-Setup-<version>.exe` |
| macOS | the `.dmg` file |
| Linux, 64-bit | the `.AppImage` file |

You need that file only once: from then on Lyra updates itself. The other files of a release (`.yml`, `.blockmap`, `.zip`) are what installed copies read to update. If a release has no file for your system, that version is not available for it.

The program takes about 400 MB. Market data and backtests take more as you add them.

> [!NOTE]
> Lyra is in beta, and every beta version is published as a **Pre-release**. Install the newest one: it will then receive the next betas and the final release by itself.

To check a download, compare its SHA-256 with the one GitHub shows next to the file: `certutil -hashfile <file> SHA256` on Windows, `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux.

## Install

### Windows

1. Run `Lyra-Setup-<version>.exe`.
2. When the installer asks who Lyra is for, choose **Only for me**. Updates then install without asking for an administrator; with **Anyone who uses this computer**, every update asks for one, and is not installed if nobody confirms.
3. Keep the suggested folder, or choose another, and click **Install**.
4. Leave **Run Lyra** ticked and click **Finish**.

If Windows shows **Windows protected your PC**, SmartScreen is warning about a program that hasn't built a reputation yet: click **More info**, then **Run anyway**. Do it only for an installer downloaded from this page.

### macOS

1. Open the `.dmg` and drag **Lyra** into **Applications**.
2. Start Lyra from **Applications**. Started from the disk image it works, but it can't update itself.
3. If macOS says it can't open Lyra, go to **System Settings › Privacy & Security**, find the message about Lyra and click **Open Anyway**.

### Linux

1. Make the file executable, with `chmod +x Lyra-*.AppImage` or from the file's properties.
2. Start it: `./Lyra-<version>.AppImage`.
3. Keep it in a folder you can write to, for example `~/Applications`: Lyra updates by replacing this file.

On Ubuntu 22.04 and later, AppImages need FUSE 2: `sudo apt install libfuse2` (on 24.04, `libfuse2t64`).

## First steps

- **First start.** It takes a little longer: Lyra prepares its folder and starts its engine. Python and everything else it needs come with it.
- **Account.** None is needed for Studio, backtests, View, Data and Live. Sign in with your Lyra Capital account for the marketplace, messages, feedback and your profile. During the beta the account comes with your invitation email; at the first sign-in Lyra asks you to choose your own password.
- **Data keys.** Some sources need your own key, for example Polygon for earnings and financial statements, or FRED for macro series and policy rates. Add them in **Settings › Brokers and data keys**; they stay on this computer.
- **AI agent.** It runs on a model on your computer, through [Ollama](https://ollama.com): install Ollama and at least one model to use it.
- **Live trading.** MetaTrader 5 needs Windows and an MT5 terminal, and trades on whatever account the terminal is logged into: start with a demo account. The paper account works everywhere.

## Updates

Lyra looks for a new version about ten seconds after it starts, then every six hours. It downloads it in the background and installs it when you close Lyra, or right away with **Restart and update**, in the notifications bell or in **Settings › Updates**. On Windows a small window shows the progress and Lyra opens again by itself; on Linux it restarts by itself too.

- **What's new** shows what each version changes.
- If live runners are on, Lyra asks before restarting: a restart stops them, and they don't start again by themselves.
- **Settings › Updates › Check now** looks for a new version immediately. If an update doesn't arrive, the same page says why, and **Open the update log** has the details.

Updates replace the program only. Your strategies, data, settings and sign-in stay as they are.

## Your files

Everything you make and download lives in the Lyra folder, outside the program:

| System | Lyra folder |
|---|---|
| Windows | `%LOCALAPPDATA%\Lyra` |
| macOS | `~/Library/Application Support/Lyra` |
| Linux | `~/.local/share/Lyra` |

Inside are `strategies`, `overlays`, `metrics`, `weights`, `indicators` and `data`; the folders Lyra keeps for itself are hidden. **Settings › Lyra folder** shows where it is and opens it. To keep it somewhere else, for example on another disk, set the `LYRA_HOME` environment variable to that folder before starting Lyra.

### Uninstall

- **Windows**: open **Settings › Apps**, find Lyra and choose **Uninstall**.
- **macOS**: drag Lyra from **Applications** to the Trash.
- **Linux**: delete the AppImage.

This removes the program, not the Lyra folder: delete that too if you want your work and data gone.

## Troubleshooting

| Problem | What to do |
|---|---|
| Lyra shows an error while starting | **Open the log** on the error page says what went wrong. An antivirus may have quarantined part of the program: check its quarantine. |
| An update never arrives | Look at **Settings › Updates**. If it can't update, download the newest version from this page and install it over the old one: your Lyra folder stays as it is. |
| The AI agent doesn't answer | Ollama must be running, with at least one model installed. |
| Something else | Write to us, as below. |

## Help and feedback

- **User guide**: [lyra-user-guide.pdf](https://lyra-capital.it/docs/lyra-user-guide.pdf), also linked at the bottom of [lyra-capital.it](https://lyra-capital.it).
- **Report a problem or suggest an improvement**: **Community › Feedback** in the app, signed in.
- **Questions that need an answer**: account menu › **My subscription** › **Contact support**. Replies arrive in **Messages**.

## Risk

Trading involves the risk of losing capital. Lyra Capital makes software for researching, validating and executing strategies: it is not a broker or an asset manager, it does not hold client money, and nothing in Lyra or on this page is financial advice or a solicitation to invest. Backtest results and past performance do not guarantee future results.

---

© 2026 Lyra Capital. All rights reserved. This repository hosts the installers and update files of Lyra; the source code is not published here.
