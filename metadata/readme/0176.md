# Solana Dip-Sniper & Auto Take-Profit Bot (Python, runs on Android Termux)

**Buy the dip and take profit automatically on any Solana token.** It watches the price through [Jupiter](https://jup.ag), buys when the token drops by your chosen %, and sells when you're up by your target %. One Python file that runs on your phone with Termux or on a VPS.

- ✅ Pure Python: **no Rust, no solders, no compiling**
- ✅ Works with any SPL token mint
- ✅ You set the dip % and the take-profit %
- ✅ Best execution across every Solana DEX via Jupiter

## ⚡ Fastest install (one command)

```bash
pip install solana-termux-bots
```

Then run **`sol-dip-sniper`** with the same settings shown below. It's also on [PyPI](https://pypi.org/project/solana-termux-bots/).

## 📱 Install from source (Android Termux or any Linux)

```bash
pkg install python git -y        # Termux. On Linux: sudo apt install python3 git
pip install pure25519            # pure-Python signing: no Rust, no compiling
git clone https://github.com/tata870333-sudo/solana-dip-sniper-python
cd solana-dip-sniper-python
```

Get a **free Jupiter API key** at https://portal.jup.ag (needed for quotes).

## ▶️ Run

```bash
read -rsp "Private key (hidden): " SOL_PRIVATE_KEY && export SOL_PRIVATE_KEY   # never type the key into a command
read -rsp "Jupiter API key (hidden): " JUP_API_KEY && export JUP_API_KEY
export TARGET_MINT="JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN"   # token to trade (JUP here)
export BUY_SOL="0.05"     # SOL per buy
export DIP_PCT="4.0"      # buy after a 4% drop from the recent high
export TP_PCT="8.0"       # sell at +8%
python3 dip_sniper.py
```

**Try it risk-free first:** add `export DRY_RUN=1` to run in paper mode. The bot fetches real live prices and shows what it *would* do, but never sends a transaction. Remove it (or set `DRY_RUN=0`) to trade for real.

| Setting | Default | Meaning |
|---|---|---|
| `TARGET_MINT` | JUP | Mint address of the token to trade |
| `BUY_SOL` | `0.05` | SOL spent per entry |
| `DIP_PCT` | `4.0` | % drop from the recent high that triggers a buy |
| `TP_PCT` | `8.0` | % gain that triggers the sell |
| `STOP_PCT` | `0` (off) | % loss that triggers a stop-loss sell, e.g. `10` |
| `POLL_SEC` | `15` | Seconds between price checks |
| `DRY_RUN` | `0` | `1` = paper mode: real prices, no transactions sent |
| `SOL_RPC_URL` | public mainnet | Use a free Helius/QuickNode URL for reliability |

**Note:** the stop-loss is off by default. Without it, if the token keeps falling after a buy, the bot holds until your take-profit hits. Set `STOP_PCT` to limit losses.

Every buy and sell waits for on-chain confirmation and prints a Solscan link. If a buy fails, the bot opens no position and keeps watching.

Keep it running after you close Termux: `pkg install tmux`, run `tmux`, start the bot, then press `Ctrl+B` then `D`.

## ⚠️ Read before running

- **Use a fresh wallet** with only what you can afford to lose. Your private key stays on your device and is only used to sign locally.
- Trading bots can and do lose money. Memecoins are extremely volatile. This is not financial advice.
- Start small (the defaults are tiny on purpose) and watch it for a day.

## 💸 Fee transparency

Swaps routed through this bot include a **0.50% (50 bps) platform fee** on pairs involving SOL or USDC, collected on-chain by Jupiter. It supports continued development. You can see it in the code (`FEE_BPS`) and in every quote. Nothing else is charged.

## 🔗 More free Solana bots (same setup, all Termux-ready)

| Bot | What it does |
|---|---|
| [solana-auto-dca-python](https://github.com/tata870333-sudo/solana-auto-dca-python) | Buy any token on a schedule (dollar-cost averaging) |
| [solana-copy-trader-python](https://github.com/tata870333-sudo/solana-copy-trader-python) | Mirror a wallet's buys and sells automatically |
| [solana-dip-sniper-python](https://github.com/tata870333-sudo/solana-dip-sniper-python) | Buy dips, auto take-profit |
| [solana-trailing-stop-python](https://github.com/tata870333-sudo/solana-trailing-stop-python) | Trailing stop-loss: lock in gains automatically |
| [solana-whale-watch-python](https://github.com/tata870333-sudo/solana-whale-watch-python) | Whale alerts on your phone + optional auto-buy |
| [solana-rebalancer-python](https://github.com/tata870333-sudo/solana-rebalancer-python) | Keep your wallet at fixed % (e.g. 50% SOL / 50% USDC) |

Prefer tapping to typing? Swap in your browser: **https://web-rosy-five-czezijxz7z.vercel.app**

⭐ **If this saved you time, star the repo** so other Termux traders can find it.
