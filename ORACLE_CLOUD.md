# Connecting the bot to an Oracle Cloud VM

> **Is this your situation?** If you created the VM in the **Oracle VirtualBox
> application on your own computer**, this file does not apply to you. That is a
> local virtual machine, not Oracle Cloud: it has **no 7-day expiry**, **no
> security lists**, and **no billing**. Use [START_HERE.md](START_HERE.md)
> instead — and ignore the "reclamation" section below entirely.
>
> This file is for instances created at <https://cloud.oracle.com> with a
> **public IP address**, which do have those things.

Oracle Cloud gives you an x86-64 Linux VM for free at the "Always Free" tier.
That is enough to run the robot — **but only if you set it up in the right
order**, because Oracle's networking and image defaults are the two things that
break this.

Read the decision table first. It saves you an hour.

---

## Step 0 — What did you actually create?

Oracle's "instances" are **Linux or Windows**; there is no GUI wizard that makes
a Windows VM unless you upload a Windows image. Two very different paths:

| What you have | Can it run the bot? | Path |
|---|---|---|
| **Linux VM** (Ubuntu, Oracle Linux, Debian…) | ⚠️ Only with Wine + the bridge. On x86-64 that works but is the fragile route | **Route B** below |
| **Windows VM** (via a custom Windows image) | ✅ Fully — this is what you want | **Route A** below |
| **ARM VM** (Ampere A1, common on free tier) | ❌ MT5 has no ARM build; Wine would need emulation | Use another instance shape |

Check the architecture. In the VM console:

```bash
uname -m
```

- `x86_64` → proceed
- `aarch64` → this instance cannot run MetaTrader 5. Oracle's free tier
  frequently defaults to **Ampere A1 (ARM)**. Recreate the instance with an
  **`VM.Standard.E2.1.Micro`** or `E3/E4/E5` shape, which are x86-64.

> The robot itself runs fine on ARM Linux (`demo`, `backtest`, `validate`,
> `dashboard` all work). It is only MetaTrader 5 that cannot.

---

## Route A — You have (or make) a Windows VM

This is the reliable path, and it is the same one described in
[WINDOWS_VM.md](WINDOWS_VM.md), just on Oracle's network.

Oracle does not offer a Windows image in the free tier. If you genuinely want
Windows, the honest cheapest route is a $10/month Windows VPS elsewhere — a
custom Windows image on Oracle is possible but Oracle charges for the Windows
licence and it is more work than it is worth for a demo test.

**If you do have a Windows instance:**

1. Connect with RDP, install MetaTrader 5, log into your Exness demo.
2. Tick **Allow algorithmic trading**, leave *Disable algorithmic trading via
   external Python API* unticked, click **Algo Trading** green.
3. Enable the bridge, from a PowerShell window on the VM:

   ```powershell
   # download mt5server.exe from https://github.com/lucas-campagna/mt5linux/releases
   .\mt5server.exe --port 18812

   New-NetFirewallRule -DisplayName "MT5 bridge" -Direction Inbound `
       -Protocol TCP -LocalPort 18812 -Action Allow
   ```

4. **Then do Step 2 below (the Oracle security list) — you must do it too.**

---

## Route B — Linux VM, running the bot here

This is what most Oracle free-tier users will be doing. Two sub-choices:

**B1 — Bot on the Linux VM, MT5 elsewhere (recommended).** MT5 lives on a
Windows box; this VM just drives it. Simple and robust.

**B2 — MT5 under Wine on this VM.** Possible on x86-64, but you are back to
Wine. Do this only if you cannot get a Windows machine.

### B1: run the bot here

```bash
sudo apt update && sudo apt install -y python3-venv python3-pip python3-dev git
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -   # optional, for the UI
sudo apt install -y build-essential

git clone -b arena/8f8e7f7c-moneyminter https://github.com/mikeo-ne/moneyminter
cd moneyminter
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install rpyc                       # needed for --mt5-host

python -m moneyminter doctor
```

`doctor` should now pass everything except the MT5 driver — that is expected,
because the terminal is not on this machine.

Verify the robot works offline, which proves the whole stack:

```bash
python -m moneyminter demo --symbols EUR/USD --polls 3000
python -m moneyminter validate --strategy trend_pullback --samples 8
```

Then point it at your MT5 machine:

```bash
python -m moneyminter connect --symbols EURUSD GBPUSD \
    --mt5-host <windows-ip> --mt5-port 18812
```

If that times out, `connect` now tells you *which* of the four causes it is —
nothing listening, wrong address, guest firewall, or Oracle's security list.

---

## Step 2 (mandatory, and the #1 reason this fails)

Oracle blocks everything inbound by default, **twice**. You must open the port in
*the cloud firewall*, and Oracle Linux/Ubuntu images also ship their own guest
firewall.

### 2a. Oracle Security List

Console → **Networking → Virtual Cloud Networks** → your VCN →
**Security Lists → Default Security List** → **Add Ingress Rules**:

| Field | Value |
|---|---|
| Source Type | CIDR |
| Source CIDR | `0.0.0.0/0` (or just your home IP `/32` — better) |
| IP Protocol | TCP |
| Destination Port Range | the port you need |
| Description | `money minter` |

Ports you may need:

| Port | Purpose |
|---|---|
| **18812** | the MT5 bridge (`--mt5-host`) |
| **8000** | the robot's dashboard |
| 22 | SSH (usually already open) |

> Restricting the source to your own IP is meaningfully safer than `0.0.0.0/0`.
> The bridge and dashboard both accept commands; do not hand them to the whole
> internet.

### 2b. Guest firewall (inside the VM)

```bash
# Ubuntu (uses ufw)
sudo ufw allow 18812/tcp
sudo ufw allow 8000/tcp
sudo ufw status

# Oracle Linux / RHEL (uses firewalld)
sudo firewall-cmd --permanent --add-port=18812/tcp
sudo firewall-cmd --permanent --add-port=8000/tcp
sudo firewall-cmd --reload
```

### 2c. Prove it locally before blaming the network

On the VM:

```bash
ss -ltnp | grep -E '18812|8000'     # is anything actually listening?
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/   # dashboard
```

If nothing is listening locally, no firewall rule will help. Start the process.

### 2d. Then from your Mac

```bash
curl -sv --max-time 5 telnet://<public-ip>:18812
```

- `Connected` → the path is open, and the bridge is up
- `Connection refused` → path open, process not running
- hangs / timeout → a firewall step above was missed

---

## Step 3 — Run it properly (not from your SSH session)

If you start the robot over SSH and close the terminal, it dies. Use `tmux`:

```bash
sudo apt install -y tmux
tmux new -s bot
source .venv/bin/activate
python -m moneyminter live --symbols EURUSD GBPUSD --timeframe M5 \
    --strategy trend_pullback --risk 0.0025 --max-positions 2 \
    --mt5-host <mt5-ip> --journal run.jsonl -v
# detach: Ctrl+B then D      reattach: tmux attach -t bot
```

Or as a systemd service, which survives reboots:

```ini
# /etc/systemd/system/moneyminter.service
[Unit]
Description=Money Minter
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/moneyminter
ExecStart=/home/ubuntu/moneyminter/.venv/bin/python -m moneyminter live \
    --symbols EURUSD GBPUSD --timeframe M5 --strategy trend_pullback \
    --risk 0.0025 --max-positions 2 --mt5-host <mt5-ip> --journal run.jsonl
Restart=on-failure
RestartSec=15

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now moneyminter
journalctl -u moneyminter -f
```

---

## Step 4 — Watch it from your phone

The dashboard is the easiest way to monitor from anywhere:

```bash
python -m moneyminter dashboard --host 0.0.0.0 --port 8000
```

It **requires a password** when bound to `0.0.0.0`:

```bash
MM_DASH_PASSWORD='something-long' python -m moneyminter dashboard --host 0.0.0.0 --port 8000
```

Then open `http://<oracle-public-ip>:8000` on your phone. See
[ANDROID.md](ANDROID.md).

> Never expose port 8000 to `0.0.0.0/0` without the password set. It can start
> and stop trading.

---

## Oracle-specific traps

| Symptom | Cause | Fix |
|---|---|---|
| Everything times out from home | Security List has no ingress rule | Step 2a |
| Works with `curl localhost`, not remotely | Guest firewall (ufw/firewalld) | Step 2b |
| `uname -m` says `aarch64` | Ampere A1 (ARM) free-tier shape | Recreate as `VM.Standard.E2.1.Micro` or E-series |
| VM vanished after a few weeks | Oracle reclaims **idle** free-tier instances | Convert to a paid "Pay As You Go" account — still free-tier priced, no reclamation |
| Out of host capacity when creating | Free-tier capacity in your region | Try another AD, or another region |
| `pip install` killed / no space | Free tier boot volume is small | `df -h`; resize the block volume in the console |
| Bridge connects then drops | MT5 terminal on the other machine closed | Keep it logged in; demo accounts expire after ~30 days idle |
| `Connection refused` on 18812 | Bridge not running | Start `mt5server.exe`; `ss -ltnp` to confirm |

### Important: this section is Cloud-only

Everything below applies to instances at **cloud.oracle.com**. A VM you made in
the VirtualBox application is unaffected — it lives on your disk and stays until
you delete it.

### The reclamation one deserves emphasis

Oracle's Always Free tier reclaims instances that are **idle for 7 days** — by
CPU, memory and network metrics. A trading bot is close to idle most of the time.
Upgrading the account to Pay As You Go (you can still stay within free-tier
limits and pay nothing) removes the reclamation policy. If you intend to leave
this running for weeks, do that first.

---

## What "working on trades" will actually look like

Once connected, the loop is:

1. the Linux VM asks MT5 (over RPyC) for the last N M5 bars
2. the strategy decides, or does nothing — most bars, it does nothing
3. the risk manager sizes the position from the stop distance, or blocks it
4. the order is sent to MT5, with the SL and TP attached **at the broker**
5. every trail step is pushed back to the broker
6. when the broker closes the position, the VM reconciles it into the journal

Nothing in that list needs a fast connection: the decisions are on closed bars,
not ticks. 50 ms of latency is irrelevant here, which is why an Oracle free-tier
VM in any region is genuinely fine.

The thing to watch is **`avg R`** — average result per trade in units of what you
risked. Give it four weeks on unchanged settings before drawing conclusions.
