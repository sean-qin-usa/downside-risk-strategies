# Recording paper trades on a Linux host

I used an always-on machine named `ai2` to collect prices while my workstation was asleep. The [runner](run_live_paper.sh) creates a Python environment, runs [signal generation](../live_signal.py) and [settles paper tickets](../settle_tickets.py). It never submits orders.

## Copy the scripts

From the repository root in Bash, replace `your-user@your-host` with the SSH destination for your machine. The runner expects the files under `~/gbc_live`.

```bash
host=your-user@your-host
ssh "$host" 'mkdir -p ~/gbc_live/live_paper ~/gbc_live/forward_signals'
scp live_paper/live_signal.py live_paper/settle_tickets.py "$host:gbc_live/live_paper/"
scp live_paper/deploy_ai2/run_live_paper.sh "$host:gbc_live/"
```

If you're moving an existing paper record, copy the latest ticket CSVs and metadata from your working directory before the first run. A fresh clone contains only part of that history. Starting without current tickets can create duplicate entries.

## Check the first run

```bash
ssh "$host" 'chmod +x ~/gbc_live/run_live_paper.sh && ~/gbc_live/run_live_paper.sh'
ssh "$host" 'tail -30 ~/gbc_live/live_paper/live_paper_log.txt'
```

Check both the signal and settlement messages. The runner prints `FIN_LIVE_PAPER` even if a Python command fails, so look for errors earlier in the log.

## Schedule weekday runs

The original collection time was 9:20 a.m. New York time. Check the remote host's timezone with `date` and use `crontab -e` there. This entry assumes the host uses New York time.

```cron
20 9 * * 1-5 $HOME/gbc_live/run_live_paper.sh
```

On a UTC host use 13:20 during U.S. daylight time and 14:20 during standard time. The optional [setup script](setup_remote.sh) replaces matching cron entries and immediately starts a run. Its fallback assumes 13:20, so check the timezone before using it.

## Keep one copy authoritative

The host's `forward_signals` folder and log are the primary record. The original Windows machine mirrored them with a local batch file. If you use a backup machine, sync the latest records before starting its generator.
