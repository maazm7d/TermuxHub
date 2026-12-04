# Solana Copy-Trading Bot (Python, runs on Android Termux)

**Automatically copy any Solana wallet's trades.** When the target wallet buys a token, you buy. When it sells, you sell. One Python file, routed through [Jupiter](https://jup.ag) for best prices, runs on your phone with Termux or on a VPS.

- ✅ Waits for on-chain confirmation and prints a Solscan link for every swap
- ✅ Pure Python: **no Rust, no solders, no compiling**
- ✅ Copies buys **and** sells of any SPL token
- ✅ Fixed buy size per copied trade, so you control the risk
- ✅ Polls every few seconds; supports the latest Solana transaction versions

## ⚡ Fastest install (one command)

```bash
pip install solana-termux-bots
```

Then run **`sol-copy-trader`** with the same settings shown below. It's also on [PyPI](https://pypi.org/project/solana-termux-bots/).

## 📱 Install from source (Android Termux or any Linux)

```bash
pkg install python git -y        # Termux. On Linux: sudo apt install python3 git
pip install pure25519            # pure-Python signing: no Rust, no compiling
git clone https://github.com/tata870333-sudo/solana-copy-trader-python
cd solana-copy-trader-python
```

Get a **free Jupiter API key** at https://portal.jup.ag (needed for quotes).

## ▶️ Run

```bash
read -rsp "Private key (hidden): " SOL_PRIVATE_KEY && export SOL_PRIVATE_KEY   # never type the key into a command
read -rsp "Jupiter API key (hidden): " JUP_API_KEY && export JUP_API_KEY
export TARGET_WALLET="wallet_address_to_copy"
export BUY_LAMPORTS="10000000"   # 0.01 SOL per copied buy
python3 copy_trader.py
```

**Try it risk-free first:** add `export DRY_RUN=1` to run in paper mode. The bot fetches real live prices and shows what it *would* do, but never sends a transaction. Remove it (or set `DRY_RUN=0`) to trade for real.

| Setting | Default | Meaning |
|---|---|---|
| `TARGET_WALLET` | (required) | The wallet whose trades you copy |
| `BUY_LAMPORTS` | `10000000` | SOL spent per copied buy (0.01 SOL) |
| `SLIPPAGE_BPS` | `150` | Max slippage (150 = 1.5%) |
| `POLL_SEC` | `5` | How often to check the target wallet |
| `DRY_RUN` | `0` | `1` = paper mode: real prices, no transactions sent |
| `SOL_RPC_URL` | public mainnet | Strongly recommended: a free Helius/QuickNode URL (public RPC rate-limits fast polling) |

**Tip:** copying works best on wallets with a long, consistent record. Check them on Solscan first. Being seconds behind the target means you buy slightly higher and sell slightly lower than they do.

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
