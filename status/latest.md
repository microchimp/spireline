# Spireline status: CLOSED (2026-12-08 05:23Z)

Written by the daily health check from the machine's own files. It plays nothing: it reads, restarts the practice loop if that is down, and publishes this page.

**In short.** CLOSED. The owner closed the project on 2026-12-08 (decision D71 in `docs/DECISIONS.md`): nothing runs any more. The practice loop and the lab scheduler are stopped, the three scheduled tasks and the weekly cloud report are disabled, and this page is not rewritten. The code, the fighters, the data and the published simulator stay. [docs/LIGHTS_OUT.md](../docs/LIGHTS_OUT.md) says how to start again.

**The last figures.** The player got past the first Act 3 boss in 27.7 of 100 fights it finished itself on 2026-11-27 (give or take 4.6; 2,000 runs) and 22.5 on 2026-12-04 (give or take 8.8; 500 runs); the rule said under 32 means close. The judge rejected every fighter offered since 25 November (v9, v10, v11); the last, v11, on 2026-12-08 with 20 against 26 first-Act-3-boss kills on 500 paired runs. The practice loop played about 14,000 fights a day to the end.

The machine's own last reading, taken at 05:23Z while it was being stopped, follows unchanged.

- AMBER: stopped on purpose: the file referee/health/STOP exists, so the practice loop is not restarted
- AMBER: the lab has a HALT file: it does no work until the file is removed

**The lab runner** (the scheduler that runs the judge and the weekly test) is working: it last reported under two minutes ago and is idle. In the last day it finished 1 jobs; none failed.

**The practice loop** is stopped on purpose (the file referee/health/STOP exists); this check does not restart it.

**The whole-run judge** (the test that decides whether a new fighter is kept) has the champion at generation 22 (promoted 2026-11-25); the newest generation folder is gen23. It has finished 54 judgements in all; the last, on 2026-12-08, was rejected for candidate-fight-v11 on 500 paired runs.

**The weekly real-game test** last ran on 2026-12-04 (it began 2026-12-04 19:06Z and finished 2026-12-04 21:33Z). The next is due 2026-12-11, in 3.6 days.

**Getting past the first Act 3 boss.** In the newest finished test (2026-12-04, generation 22, 500 runs) the player got past the first Act 3 boss in 20 of the 89 fights it finished itself: 22.5 in 100, give or take 8.8. Counting every arrival at that boss, including fights where the referee lost its place and a stand-in played on, it is 20 of 108: 18.5 in 100, give or take 7.5; the stand-in played on in 19 of those 108 arrivals. The January rule says 35 or more in 100 means continue and under 32 means stop; in between, one more test. The reading today is under the stop line.

**Disk.** 1624 GB free of 1863 GB.

**Open alerts.** None.

## Since the last check

Since the check of 2026-12-07 10:00Z:
- The practice loop promoted fighter v11 over v10 on 2026-12-07 23:17Z.
- The whole-run judge finished a judgement on candidate-fight-v11 (2026-12-08 02:18Z): rejected, 500 paired runs.
- Alert cleared: gym-plateau.txt.

## Repairs

- Nothing needed repair.

## The figures

| figure | value |
| --- | --- |
| colour | AMBER |
| checked | 2026-12-08 05:23Z |
| runner status age (s) | 70 |
| runner processes | 0 |
| runner job now | - (None) |
| jobs finished, last 24 h | 1 |
| failed jobs / steps, last 24 h | 0 / 0 |
| paused for the night window, last 24 h | 0 |
| kinds backing off | none |
| last tree checked out | 2ed62ee |
| practice loop processes | 0 |
| practice loop running since | n/a |
| practice loop log age (s) | 67 |
| newest daily summary | 2026-12-07: 16102 fights, 21.2 h played, 2.8 h waited |
| fighters promoted in all | 8 |
| newest fighter version | 11 |
| champion generation | 22 |
| newest generation folder | 23 |
| judgements finished | 54 |
| newest weekly test | 2026-12-04T1906 |
| weekly test age (days) | 3.43 |
| next weekly test due | 2026-12-11 19:03Z |
| test running now | no |
| door passes, player-finished | 20 of 89, 22.5 in 100, give or take 8.8 |
| door passes, all arrivals | 20 of 108, 18.5 in 100, give or take 7.5 |
| lost-track arrivals | 19 of 108, 17.6 in 100, give or take 7.3 |
| disk free (GB) | 1624.1 |
| lock-file lines | none |
| open alert files | 0 |
