# Holdout protocol

Written 2026-09-02, deliberately **before** the score-normalisation re-baseline
finished running. A holdout declared after seeing a result is not a holdout; it
is a search for a window that agrees with you. This document is the commitment,
made while the answer was still unknown.

## Why this exists

A council review on 2026-09-02 flagged that the original V4 validation and all
ten subsequently-rejected ideas were measured against the **same fixed
2022-01-01..2026-06-30 nine-window dataset**. Every additional pass over
recycled data is worth less than the last, and by test eleven the number that
comes back is partly a measure of how many times the data has been asked.

## What is already spent, and cannot be reused

| Window | Spent on | Date |
|---|---|---|
| 2022-01-01 .. 2026-06-30 | The 9-window walk-forward: original validation plus 11 graded experiments | ongoing |
| 2026-07-01 .. 2026-08-11 | The first genuine blind holdout, run once on V4_PAPER's frozen config | 2026-09-01 |
| 2026-08-12 .. 2026-09-02 | Not backtested, but **thoroughly examined by eye** this session — signal accountability scoring, the UT Bot lateness diagnostic, EMAS's own distance-above-MA50 at each signal date | 2026-09-02 |

That third row matters and is easy to fool yourself about. No backtest has run
on those dates, so it is tempting to call them clean. They are not: decisions
made today were informed by looking at them. A holdout has to be unseen, not
merely un-simulated.

**Conclusion: no historical window is clean any more.** The only genuinely
untouched data is data that has not happened yet.

## The holdout

**Everything from 2026-09-03 onward, forward only.**

- Config frozen as of 2026-09-02. `V4_EXTENSION_GATE`, `V4_TP1_PARTIAL_SELL=0`
  and `V4_SCORE_NORM=train_sd` all stay OFF in the live pipeline regardless of
  what the backtest says, until this holdout is scored.
- Scored on **V4_PAPER's own closed positions**, not on a re-simulation. A
  backtest of a period cannot be a holdout for a config chosen partly by
  backtesting.
- Scored **once**, when the position count reaches the threshold below. Not
  monitored for an early read, because watching a running number and stopping
  when it looks good is the same error as picking the window afterwards.

## The bar, declared now

Minimum sample: **60 closed positions.** Below that the bootstrap done on
2026-09-01 puts the false-negative rate above 30%, which is not a test. 90 is
the number for a confident read; 60 is the point at which a result becomes worth
looking at at all. Currently at 6 (see "Count and review date" below).

**"Closed position" means FILLED and closed, not merely `status='CLOSED'`
(F-003, 2026-09-13).** A queued order that expires unfilled before ever
getting a fill also lands in `status='CLOSED'` (`exit_reason=
'UNFILLED_EXPIRED'`, `entry_date`/`filled_at` both NULL, `pnl=0`) — real
information about live executability, but never a traded position. The
explicit, single-source-of-truth filter is
`paper_common.is_filled_closed_position()` in Python, or
`status = 'CLOSED' and filled_at is not null` in SQL
(`paper_common.HOLDOUT_BAR_FILTER`) — every script or query reporting
progress toward the 60-position bar must use one of these two, not a raw
`count(*) where status='CLOSED'`. Report unfilled expiries as their own line
alongside the bar count; don't drop them, they just don't count toward it.

### Count and review date

**What counts.** Closed positions with a filled entry on or after 2026-09-03.
Today that is 6 of 60. The 10 positions that entered before 2026-09-03 are
kept for reference and are not counted. As SQL:
`status = 'CLOSED' AND filled_at IS NOT NULL AND entry_date >= '2026-09-03'`
(`paper_common.HOLDOUT_BAR_FILTER`).

**Review date: 2027-09-03.** If there are fewer than 60 counted positions by
then, we publish the count as it is and call the result too small to judge.
Nothing gets promoted. The bar stays 60.

**If the market stays bearish and the system stays in cash, that is fine.** It
is not a reason to change the gate, the bar, or the config.

Judged against the historical distribution the walk-forward produced:

| Outcome | Reading |
|---|---|
| Position win rate 24-37% **and** profit factor > 1.0 | Consistent with the validated backtest. The edge survives contact with live data. |
| Win rate inside 24-37% but profit factor < 1.0 | The hit rate holds and the payoff does not. Points at exits or costs, not selection. |
| Win rate below 24% | Either the live engine's fills differ from the backtest, or current conditions are outside 2022-2026. Both need diagnosis before any further tuning. |
| Win rate above 37% | Suspicious rather than good. Check for leg-vs-position counting before celebrating — that exact error inflated the published number from 26.3% to 49.3% once already. |

Alpha versus IHSG is recorded but is **not** the pass condition, because 60
positions over a few months is far too short a span for an alpha figure to mean
much, and dressing it up as one would be the same overreach this protocol exists
to prevent.

## What this protocol forbids

- Re-running the nine windows to justify a change and calling the result
  validation. It is now a development set, not a test set.
- Declaring any historical slice a holdout retroactively.
- Reading the live record early and stopping at a flattering point.
- Shipping a config change to the live pipeline because the backtest liked it,
  while this holdout is open.

## What it does not forbid

Research on the nine windows continues — it is the right tool for *ruling
things out* and for diagnosing mechanism, which is most of what it has been
used for. What changed is the claim it can support: it can now say "this idea is
not worth pursuing", but it can no longer say "this idea is validated". Only
forward data can say the second thing.

## Related

- `docs/V3_FINDINGS_LOG.md` — the 2026-09-01 blind-holdout entry (the previous
  one, now spent) and the eleven graded experiments.
- `docs/MASTERPLAN.md` — the real-capital readiness criteria this feeds.

---

# Amendment, 2026-09-05: three rules the methodology audit forced

The audit in `docs/V3_FINDINGS_LOG.md` (commit `140d40f`) established three
things this protocol did not cover. Each becomes a rule, because each one has
already produced a wrong answer that shipped.

## Rule 1 — the nine windows are closed for promotion, not just "weak evidence"

The earlier wording said the nine windows can no longer say "this idea is
validated". In practice that softness was ignored: `BANDAR_SIZING` went live on
the strength of a nine-window run.

The rule is now mechanical. **No configuration change reaches the live pipeline
on the strength of a nine-window result, whatever the margin.** The nine windows
may rule an idea *out*. They may not let one *in*. The only promotion evidence
is forward data scored under the holdout above.

## Rule 2 — a partition re-cut is a mandatory pre-filter, run before anything else

Every result must be reproduced on all three cuts before it is reported at all:

| Cut | Definition |
|---|---|
| `orig` | 6-month test windows from 2022-01-01 |
| `shift3mo` | the same, shifted one quarter to 2022-04-01 |
| `quarterly` | 3-month test windows from 2022-01-01 (18 windows) |

A window boundary is an arbitrary choice, so a result that only survives one
placement of the boundary is a property of the boundary. Measured on
2026-09-05, this is not hypothetical:

| Config | orig | shift3mo | quarterly |
|---|---|---|---|
| walk-forward alpha, adopted config | +22.50% | +22.89% | +8.51% |
| worst drawdown | −22.41% | **−30.02%** | **−30.02%** |

`BANDAR_SIZING` — which is **in production right now** — cleared the drawdown
leg by 0.10pp on `orig` and loses it by 3.81pp on *both* alternate cuts. It was
adopted on the one cut that happened to be cut first.

It stays in production anyway: V4_PAPER's config is frozen at 7 of 60 closed
positions and rewriting it mid-holdout would destroy the only clean test this
project has. That is a deliberate, disclosed cost, not an endorsement.

## Rule 3 — the hypothesis and its metric are written down before the run

The audit could only establish that **at least 262 distinct configurations**
have been graded against these windows. "At least", because nothing was
recorded; 262 is a floor recovered from CSVs and git history. Under a zero-edge
null, the best of 262 draws would be expected to return about **+52.71%** mean
alpha — so the reported +26.27% cannot be used as evidence of an edge, only as
evidence that the manual filtering was not the worst case.

The count has to be knowable in advance. Before a sweep runs, append one line to
`docs/EXPERIMENT_REGISTER.md`:

    date | what varies | how many cells | the ONE metric that decides | pre-run prediction

The metric is the part that matters most. Eleven selection experiments were
graded on hit rate and direction accuracy — the single axis on which the entry
filter is provably average — while the axis where it is significant (the fatness
of the right tail; see the 2026-09-05 entry in the findings log) went unmeasured
for months. Choosing the metric after seeing the numbers is how that happens.

## Rule 4 — costs are on by default

`V4_SLIPPAGE` defaults to `"0"`. Every headline figure this project has
published therefore assumes a fill at the exact close with no spread paid and no
market impact, on an exchange where the strategy's own exits are market-on-close
in names trading a billion rupiah a day. Any number reported outside an explicit
cost-sensitivity study runs with slippage **on**.

---

# Amendment, 2026-10-01: a 5-trading-day gap in the holdout record, caused by an infra outage, is permanent and unrecoverable

Between 2026-09-14 and 2026-09-30 (13 trading days), the `index_eod` ingestion silently broke
(audit finding F-023), causing `daily_gate_summary` to default to `regime=NEUTRAL, regime_ok=false`
for all 13 days regardless of the real market state. After the ingestion bug was fixed, the real
regime for those 13 days was recomputed by replaying `backtest_v4.py`'s actual scoring functions
against backfilled index data (not a reimplementation — the same functions the live pipeline
calls), and validated against a known-good anchor date just before the outage (2026-09-11, exact
match).

**The recompute split the 13 days into two groups, and only one of them matters to this holdout:**

| Dates | Real regime | Real `regime_ok` | Qualifying signals that existed | Consequence for the holdout record |
|---|---|---|---|---|
| 2026-09-14 .. 09-18 (5 days) | BULLISH | **true** | 15/day, real | **V4_PAPER missed 5 real trading opportunities live.** This is a genuine gap, not a null result. |
| 2026-09-21 .. 09-24 (4 days) | BULLISH | false | 0 | Would have produced zero signals even with working infra — inconsequential. |
| 2026-09-25 .. 09-30 (4 days) | BEARISH | false | 0 | Same — inconsequential. |

**This gap cannot be closed, and must not be closed by inference.** Whatever entries would have
been taken on 2026-09-14..09-18 under a working pipeline cannot be added to `paper_positions`,
`backtest_trades`, or `paper_account` after the fact. Doing so would be hindsight-selected: the
entries would be chosen with full knowledge of how those five days of real price action actually
played out, which is precisely the kind of contamination this entire protocol exists to prevent.
**The holdout record for 2026-09-14..09-18 is permanently missing those 5 days of real opportunity,
full stop.** The sample-size bar in "The bar, declared now" above is not adjusted to compensate —
a smaller true sample is the honest cost of the outage, not something to paper over by counting
differently.

What *was* corrected, because it is display/diagnostic data never read back into trading
decisions, not part of the holdout's trade record itself: `daily_scoreboard` (full-universe scores,
4,325 rows for the 13-day window), `daily_gate_summary` (the regime diagnostic itself, now showing
the true computed values instead of the broken NEUTRAL default), and `daily_qualifying_signals`
(the real 15/day entry-candidate lists for the 5 BULLISH days, 75 rows total — shown on
`/screener` and `/leaderboard` for historical accuracy, never fed back into `paper_signal_scan.py`).

The root-cause bug (a silently-missing index feed defaulting to a fabricated NEUTRAL regime instead
of halting) is fixed and guarded against recurrence (`T-GUARD-1`, branch
`fix/index-eod-missing-guard`): any future occurrence will now skip scoring entirely and alert,
rather than silently producing a wrong regime that looks like a normal day.

---

# Known limits of paper fills (added 2026-11-26)

Read-only audit of the 16 filled, closed paper positions (6 of them count toward the 60). No config or code was changed.

- Entries are booked at the day's open, even though the order may fill later in the day (fill times run from 09:14 to 15:33 WIB). A stock that rises after the open is bought cheaper on paper than it would be in a real account.
- TP1 sales and add-on buys can be stamped after the close and booked at that day's open price. A real account following the end-of-day alert would buy at the next open.
- Two stops (SGER, SMMT) were booked at prices that never traded that day. Both make paper look worse than a real account would have done.
- Two exits (PACK, PPGL) happened while the stock was suspended, so nobody could have sold at those prices.
- Since 2026-10-19 the IDX auto-reject floor (ARB) is 7%, and the engine cannot detect a 7% ARB-locked bar. Exits on such days are booked as if the stock could be sold. All 16 closed trades closed before that date, so the current result is not affected. Later ones may be.
- No slippage is modelled. Fees are (0.18% buy, 0.28% sell).
- 91% of the paper profit comes from one trade (SEMA).

The holdout is a fair test of whether the rules have an edge. It is not a forecast of rupiah returns in a real account; expect real results to be 0 to 20 percent lower (an estimate from the audit, not a measured number).