# Safety-gate activity — real counts from `~/.padre-bot/bot.log`

Pulled 2026-12-03, refreshed 2026-12-04, re-pulled live 2026-12-22. These
are plain counts of log lines the live bot has written since its first run
(2026-11-11), proving the safety pipeline runs for real on every scan
cycle, not just in tests.

| Event | Count (2026-12-22) | Meaning |
|---|---|---|
| `SCAN` cycles logged | 2,403 | Total discovery scans run (every ~5 scan cycles, see `CFG.scanEvery`) |
| `SKIP-RUG` | 165 | Candidates rejected by RugCheck (danger risk, low LP-lock, high dev/insider holding, or ≥3 insider networks) |
| `SKIP-SAFETY` | 111 | A safety check (rug/social/ATH/serial-dev) threw (API error/timeout) — fails closed, candidate skipped, not bought |
| `SKIP-AUTO` | 4 | A candidate cleared every pre-buy check but AUTO mode's own re-quote/cap/drift/impact check rejected it right before the swap |
| `SKIP-X` | 25 | No X/Twitter presence listed, a reused handle across two mints, or an X link that isn't an account |
| `SKIP-ATH` | 5 | Rejected as "late zone" or "dead runner" by the CoinGecko/GeckoTerminal ATH gate |
| `SKIP-SERIAL` | 0 | No candidate has yet been rejected specifically for ≥10 pump.fun launches/24h (the serial-dev *halving* at 5-9 launches has fired — see `insiderHalved`/`serialHalved` flags on individual proposals — but no candidate has hit the full 10+ skip threshold yet) |

For scale: 165 `SKIP-RUG` + 111 `SKIP-SAFETY` + 4 `SKIP-AUTO` + 25 `SKIP-X`
+ 5 `SKIP-ATH` = **310 real rejections** against **17 trades actually
taken** (9 of them AUTO-mode) — the gate stack is doing real work, not
passing everything through. **None of these counts have moved since
2026-12-06** — the gate stack hasn't rejected anything new because the
bot's own cash-floor gate (`FLOOR hit, no new buys`) now fires before a
candidate is even scored, every ~5 minutes, 16 days running (see
`real-trade-history.md`'s "Dormant since 2026-12-06" section for the full
daily count).

*(Updated 2026-12-04 from a fresh `grep -c` over the live `bot.log`; the
2026-12-03 figures above this line in git history read 1,589/111/38/4/2/1/0
— the bot kept scanning and rejecting candidates in the background between
the two reads, same gates, same thresholds. Re-pulled 2026-12-22: every
count grew once more through 2026-12-06, then froze — consistent with the
bot's last trade and last PROPOSE both landing 2026-12-06.)*
