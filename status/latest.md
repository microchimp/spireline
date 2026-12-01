# Spireline status: RED (2026-12-01 03:10Z)

Written by the daily health check from the machine's own files. It plays nothing: it reads, restarts the practice loop if that is down, and publishes this page.

**In short.** RED: something needs attention.

- RED: a new alert file appeared: gym-plateau.txt
- AMBER: the lab runner's log shows trouble in the last day (1 job(s) ended with an error; 1 step(s) failed)

**The lab runner** (the scheduler that runs the judge and the weekly test) is working: it last reported under two minutes ago and is idle. In the last day it finished 2 jobs; trouble: 1 ended with an error, 1 steps failed, 0 kinds are backing off, 0 were killed at their time limit.

**The practice loop** (the loop that plays fights to train the fighter) is running (since 2026-11-21 13:53Z). Its newest daily summary, for 2026-11-30, says it played 16,393 fights: 21.7 hours playing, 2.3 hours waiting (it waits while the judge or the weekly test holds the machine). Its log last wrote under two minutes ago. 7 fighter versions have been promoted in all; the newest is v10 (2026-11-28).

**The whole-run judge** (the test that decides whether a new fighter is kept) has the champion at generation 22 (promoted 2026-11-25); the newest generation folder is gen23. It has finished 52 judgements in all; the last, on 2026-11-27, was rejected for candidate-fight-v9 on 800 paired runs.

**The weekly real-game test** last ran on 2026-11-27 (it began 2026-11-27 19:04Z and finished 2026-11-28 01:39Z). The next is due 2026-12-04, in 3.7 days.

**Getting past the first Act 3 boss.** In the newest finished test (2026-11-27, generation 22, 2000 runs) the player got past the first Act 3 boss in 105 of the 379 fights it finished itself: 27.7 in 100, give or take 4.6. Counting every arrival at that boss, including fights where the referee lost its place and a stand-in played on, it is 105 of 449: 23.4 in 100, give or take 4.0; the stand-in played on in 70 of those 449 arrivals. The January rule says 35 or more in 100 means continue and under 32 means stop; in between, one more test. The reading today is under the stop line.

**Disk.** 1625 GB free of 1863 GB.

**Open alerts.** gym-plateau.txt (changed 2026-12-01).

## Since the last check

Since the check of 2026-11-30 10:00Z:
- New alert: gym-plateau.txt.
- Alert cleared: train.txt.

## Repairs

- Nothing needed repair.

## The figures

| figure | value |
| --- | --- |
| colour | RED |
| checked | 2026-12-01 03:10Z |
| runner status age (s) | 6 |
| runner processes | 2 |
| runner job now | - (None) |
| jobs finished, last 24 h | 2 |
| failed jobs / steps, last 24 h | 1 / 1 |
| kinds backing off | none |
| last tree checked out | b30c19c |
| practice loop processes | 2 |
| practice loop running since | 2026-11-21 13:53Z |
| practice loop log age (s) | 53 |
| newest daily summary | 2026-11-30: 16393 fights, 21.7 h played, 2.3 h waited |
| fighters promoted in all | 7 |
| newest fighter version | 10 |
| champion generation | 22 |
| newest generation folder | 23 |
| judgements finished | 52 |
| newest weekly test | 2026-11-27T1904 |
| weekly test age (days) | 3.34 |
| next weekly test due | 2026-12-04 19:03Z |
| test running now | no |
| door passes, player-finished | 105 of 379, 27.7 in 100, give or take 4.6 |
| door passes, all arrivals | 105 of 449, 23.4 in 100, give or take 4.0 |
| lost-track arrivals | 70 of 449, 15.6 in 100, give or take 3.4 |
| disk free (GB) | 1624.6 |
| lock-file lines | none |
| open alert files | 1 |
