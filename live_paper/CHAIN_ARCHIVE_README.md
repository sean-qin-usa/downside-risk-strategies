# Daily U.S. option-chain archive

The archive keeps a snapshot of both puts and calls for each U.S. symbol with a listed chain. It records every available strike and expiration so a later study can use the quotes that were visible that day. [Paper signals](live_signal.py) run separately. The archive sends no orders.

## Capture a day

Check the destination in [archive_config.py](archive_config.py) before the first run. The original Windows setup wrote to `%USERPROFILE%\Box\GBC_data\chain_archive`. Set `CHAIN_ARCHIVE_ROOT` to choose a different directory.

From the project root, build the list of optionable symbols and then collect the chains.

```bash
python live_paper/build_optionable_universe.py --force
python live_paper/chain_archive.py
```

The [universe builder](build_optionable_universe.py) checks the NASDAQ Trader symbol list for available chains. The original schedule refreshed that list weekly and ran the [collector](chain_archive.py) at 5:30 p.m. on weekdays. The Windows scheduling and mirror batch files were local to the original host. For another machine, configure those jobs separately.

## Check a snapshot

Open the manifest for the date you want, then use the [example reader](read_chain_archive.py) to load its Parquet files.

| Path under the archive root | Contents |
| --- | --- |
| `_universe/optionable_latest.csv` | Most recent symbol list |
| `_universe/optionable_YYYY-MM-DD.csv` | Historical membership |
| `date=YYYY-MM-DD/part-*.parquet` | Compressed quotes grouped by date |
| `date=YYYY-MM-DD/_manifest.json` | Counts, file sizes and elapsed time |
| `date=YYYY-MM-DD/_done_tickers.txt` | Symbols already processed if the run stops |

Each row identifies a contract by `ticker`, `right`, `expiry` and `strike`. Dates and timing fields include `asof`, `snapshot_ts`, `dte` and `lastTradeDate`. Quote fields include `lastPrice`, `bid`, `ask`, `volume`, `openInterest`, `impliedVolatility`, `inTheMoney` and `spot`.

Quotes from yfinance can be delayed. The snapshot time records the collection, and open interest reflects the latest value published by the vendor.

## Storage and retries

Allow roughly 100–300 MB per day compressed. The collector keeps old partitions. A rerun uses the daily checkpoint to resume work. Set `CHAIN_ARCHIVE_WORKERS` to adjust concurrency and `CHAIN_ARCHIVE_DRIVE` for an optional mirror path.
