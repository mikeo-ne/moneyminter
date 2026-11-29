# Start here — your setup, step by step

You have:

- an **Intel MacBook (2017)** — so VirtualBox can run x86 Windows
- **VirtualBox** with a **Kali Linux VM** ("mike", Ubuntu 64-bit, 2048 MB, 25 GB, NAT)
- an **Oracle Cloud** account

This file is the shortest path from that to a bot placing demo trades. Follow it
in order and don't skip ahead.

---

## The one thing to understand first

**Kali is Linux, and MetaTrader 5 does not exist for Linux.** Not "is hard" —
there is no build. The Python package ships `win32`/`win_amd64` wheels only.

So MetaTrader 5 must run on **Windows**. Your options, in order of how well they
work:

| # | Where MT5 lives | Where the bot runs | Verdict |
|---|---|---|---|
| **1** | Windows VM in VirtualBox on your Mac | same Windows VM | **Easiest.** Everything in one place |
| 2 | Windows VM on your Mac | your Kali VM | Fine, one extra step (`--mt5-host`) |
| 3 | Oracle Windows VM | Oracle VM | Works if Oracle gives you a Windows image |
| 4 | MT5 under Wine in Kali | Kali | Possible, fragile — last resort |

Start with **#1**. It is the least number of moving parts and it uses what you
already have.

---

## Path 1 — Windows VM + bot, both in VirtualBox

### Step 1. Create the Windows VM

VirtualBox → **New**

| Field | Value |
|---|---|
| Name | `MT5` |
| ISO | Windows 10 or 11 **x64** ISO ([microsoft.com](https://www.microsoft.com/software-download/windows11)) |
| Type/Version | Microsoft Windows / Windows 10 (64-bit) |
| Memory | 4096 MB (your host has enough; 2048 works but is tight with Kali also running) |
| Processors | 2 |
| Disk | 40 GB, dynamically allocated |

> **Give it 4 GB of RAM.** Your Kali VM is using 2048 MB and both will run at
> once. If the Mac feels starved, shut Kali down while installing Windows.

### Step 2. Install Windows, then MT5

Inside Windows: install MT5 from <https://www.metatrader5.com/en/download>,
launch it, log into your **Exness demo** (`477834104`, `Exness-MT5Trial9`).

Then, in MT5:

1. **Tools → Options → Experts** → ✅ *Allow algorithmic trading*
   Leave *Disable algorithmic trading via external Python API* **unticked**
2. Click the **Algo Trading** toolbar button until it is **green**
3. **Market Watch** (`Ctrl+M`) → right-click → **Show All** (so `EURUSDm` appears)

### Step 3. One-command setup

In the Windows VM, open **PowerShell as Administrator**:

```powershell
cd $env:USERPROFILE
git clone -b arena/8f8e7f7c-moneyminter https://github.com/mikeo-ne/moneyminter
cd moneyminter
Set-ExecutionPolicy -Scope Process -Bypass -Force
.\deploy\setup-windows.ps1
```

It installs Python + git if needed, builds the venv, installs `MetaTrader5`,
runs the test suite and `doctor`, and starts the bridge.

### Step 4. Connect and test

```powershell
.\.venv\Scripts\Activate.ps1
python -m moneyminter connect --symbols EURUSD GBPUSD
```

Look for your account number, balance, `EURUSDm` with a `✓`, and a sensible
`example trade ... lots`.

Then a dry run (sends **no** orders, just logs what it would do):

```powershell
python -m moneyminter live --symbols EURUSD GBPUSD --timeframe M5 `
    --strategy trend_pullback --dry-run -v
```

Let it run an hour. Then arm it on the demo:

```powershell
python -m moneyminter live --symbols EURUSD GBPUSD --timeframe M5 `
    --strategy trend_pullback --risk 0.0025 --max-positions 2 --journal run.jsonl -v
```

**That's it — that is the bot working on trades.**

---

## Path 2 — Kali runs the bot, Windows VM executes

Same as Path 1, except the bot runs in Kali and reaches MT5 across the network.
Do this if you prefer the Linux environment you already have.

### Step 1. Fix the Windows VM's networking

Your Kali VM is on **NAT**, which is one-way: it can reach out, nothing can
reach in. That is why host↔guest connections fail and look like a firewall
problem.

For the **Windows** VM: **Settings → Network → Adapter 1 → Attached to: Bridged
Adapter**, then choose your Mac's active interface (Wi-Fi or Ethernet).

Inside Windows, get its address:

```powershell
ipconfig
# IPv4 Address . . . : 192.168.1.42     <-- note this
```

### Step 2. Start the bridge on Windows

Download `mt5server.exe` from
<https://github.com/lucas-campagna/mt5linux/releases> into the Windows VM:

```powershell
.\mt5server.exe --port 18812
```

### Step 3. From Kali, point the bot at it

```bash
cd ~/moneyminter && source .venv/bin/activate
python -m moneyminter connect --symbols EURUSD GBPUSD \
    --mt5-host 192.168.1.42 --mt5-port 18812
```

If Kali is also on NAT and cannot see the bridged Windows VM, switch Kali to
**Bridged** too (VM **Settings → Network**).

---

## Path 3 — Oracle Cloud

See **[ORACLE_CLOUD.md](ORACLE_CLOUD.md)**. Two things to check before anything
else:

```bash
uname -m        # aarch64 == ARM == MetaTrader 5 cannot run there
cat /etc/os-release | head -2
```

Oracle's free tier often defaults to **Ampere A1, which is ARM**. The bot itself
runs fine on ARM; MT5 does not. Recreate the instance as
`VM.Standard.E2.1.Micro` (x86-64) if you need it to host MT5.

---

## Order of operations that actually works

Whatever path you pick, do these in this order. Each one is a checkpoint:

```
1. python -m moneyminter doctor            # environment sane?
2. python -m moneyminter demo --polls 3000 # whole robot works, no broker
3. python -m moneyminter connect ...       # broker reachable, symbols resolve
4. python -m moneyminter live ... --dry-run   # sees setups, sends nothing
5. python -m moneyminter live ... --risk 0.0025   # demo trades
6. python -m moneyminter validate --samples 8     # is the strategy any good?
```

**Do not skip 2.** It exercises the identical order-placing code against a fake
terminal in 20 seconds. If lot sizes or stop placement are wrong, you find out
there instead of on the account.

**Do not skip 4.** It will look boring — most bars produce no signal. That is
the strategy working as designed.

---

## What you should see

`connect`:

```
DEMO account #477834104 — Your Name
  Server        : Exness-MT5Trial9
  Balance       : 10,000.00 USD   Equity: 10,000.00   Free margin: 10,000.00

Symbols:
  ✓ EUR/USD   -> EURUSDm     price 1.08512   spread 7 pts  min lot 0.01  | example trade 0.12 lots | 600 bars
```

`live` once it takes a trade:

```
[14:32:05] equity 10,000.00 (+0.00) | open 0 | trades 0 | avg +0.00R
          Opened EUR/USD BUY @ 1.08512 SL 1.08398 TP 1.09313 — uptrend pullback
[15:47:20] equity 9,975.30 (-24.70) | open 0 | trades 1 | avg -1.00R
          Position 123456789 closed by broker: stop loss (P&L -24.70)
```

That second `closed by broker` line is the important one: the **broker** took you
out at the stop, and the robot reconciled it with the real fill price. Most exits
are stop-outs — expect that.

---

## If something fails

```bash
python -m moneyminter doctor
```

It checks the platform, Python version, the MT5 bundle or binary, each driver,
the backend, and an offline session — marking ✓/✗ with the fix under each ✗.

| Message | Meaning |
|---|---|
| `nothing is listening on port 18812` | Path is fine; the bridge process is not running |
| `did not answer ... within 6s` | Something is dropping traffic: cloud security list, guest firewall, or VM NAT |
| `does not resolve` | You used a private 10.x address from outside |
| `This is ARM Windows` | `MetaTrader5` has no `win_arm64` wheel — use an x86-64 Windows |
| `no usable Wine runtime` | The macOS bundle can't be driven — use a Windows VM instead |
| `setup gone` in the log | Normal: price ran past the stop before the order went out, trade skipped |

---

## Honest expectations

The VM gets you a **correct environment**, not a **profitable strategy**. The
bundled strategies are well-built and unproven. You will likely lose a little on
demo at first; that is the normal outcome and it is what the testing is for.

The number to watch is **`avg R`** — your average result per trade, in units of
what you risked. Above zero over a few hundred trades is worth investigating.
Deeply below zero means don't fund it, however good the equity curve looks.

Four weeks on unchanged settings before any conclusions.
