# research_webapp

## Setup

After cloning, run once to enable the pre-commit version hook:

```sh
git config core.hooksPath .githooks
```

> On Windows, run this from Git Bash.

## Usage

Simply open `index.html` in your web browser (Chrome, Edge, or any Chromium-based browser recommended).

For firmware updates, use the dedicated `web-dfu` app instead — this app is for research data collection only.

## Time synchronization

The pills' clocks are never adjusted. Each pill free-runs and stamps every IMU
sample with its own local clock (µs since that pill's boot), so raw timestamps
from different pills aren't comparable — the webapp learns each pill's clock
and maps everything onto one shared timeline:

1. **Sync bursts** — on connect and every 30 s per pill, the webapp performs 6
   timed round trips: host time before, read the pill's clock, host time after.
   The pill's clock value is taken at the midpoint, so offset error is bounded
   by RTT/2. The pill's clock is read via a timed GATT read of the command
   characteristic (new firmware answers with uptime as a little-endian int64
   µs; fast and unaffected by streaming load), falling back to a timed
   `get-status` round trip on old firmware.
2. **Min-RTT filtering** — only the lowest-RTT sample of each burst is kept;
   BLE connection-interval scheduling randomly inflates the others.
3. **Per-pill linear fit** — kept samples accumulate (~2 h of history) and are
   least-squares fitted as `host_us = m·dev_us + b`. The offset `b` removes the
   boot-time difference; the slope `m` removes crystal drift (tens of ppm). An
   implausible slope (>±1000 ppm) falls back to offset-only, and a detected
   reboot resets that pill's fit history.
4. **Applied at export** — samples are stored with raw firmware timestamps; the
   fit is applied when the CSV is built. Each sample maps to synced Unix µs,
   then the shared session start (earliest synced timestamp across all pills)
   is subtracted to produce the `Time_us` column, so all pills share one zero.

### CSV format

```
# session_start_unix_us,1751990000000000
# session_start_iso,2026-07-08T15:53:20.000Z
# frames_lost,PillA (ID1):0,PillB (ID2):2
PillA (ID1),,,,,,,,PillB (ID2),,,,,,,
SampleIndex,Time_us,AccelX_ms2,AccelY_ms2,AccelZ_ms2,GyroX_dps,GyroY_dps,GyroZ_dps,SampleIndex,...
```

- `Time_us` is µs since the session start; add `session_start_unix_us` back to
  recover absolute Unix time. It is empty for a pill that never completed a
  sync burst.
- `frames_lost` counts BLE data frames (up to 10 samples each) that the pill
  sent but the browser never received, detected via the per-frame `seq`
  counter new firmware stamps into every data packet. Nonzero means that
  pill's rows have holes which `SampleIndex` silently closes over — use
  `Time_us` jumps to locate them. `n/a` means pre-seq firmware (no detection).
- The `#` metadata lines must be skipped when parsing, e.g.
  `pd.read_csv(path, comment='#')`.

Verified in simulation: a 30 ppm drift is recovered to <1 ppm, with ~0.2 ms
mapping error under ±1.5 ms measurement noise — well inside one 20 ms sample
period at 50 Hz. See `docs/time-sync-findings.md` in the workspace root for the
full analysis.
