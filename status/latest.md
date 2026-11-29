# Spireline status: RED (2026-11-29 10:00Z)

Written by the daily health check from the machine's own files. It plays nothing: it reads, restarts the practice loop if that is down, and publishes this page.

**In short.** RED: something needs attention.

- RED: the lab runner's status file cannot be read (the first line of LAB/status.txt is not in the usual form)

**The lab runner** could not be checked: the first line of LAB/status.txt is not in the usual form. In the last day it finished 2 jobs; none failed.

**The practice loop** (the loop that plays fights to train the fighter) is running (since 2026-11-21 13:53Z). Its newest daily summary, for 2026-11-28, says it played 13,712 fights: 19.7 hours playing, 4.3 hours waiting (it waits while the judge or the weekly test holds the machine). Its log last wrote 12 minutes ago. 7 fighter versions have been promoted in all; the newest is v10 (2026-11-28).

**The whole-run judge** (the test that decides whether a new fighter is kept) has the champion at generation 22 (promoted 2026-11-25); the newest generation folder is gen23. It has finished 52 judgements in all; the last, on 2026-11-27, was rejected for candidate-fight-v9 on 800 paired runs.

**The weekly real-game test** last ran on 2026-11-27 (it began 2026-11-27 19:04Z and finished 2026-11-28 01:39Z). The next is due 2026-12-04, in 5.4 days.

**Getting past the first Act 3 boss.** In the newest finished test (2026-11-27, generation 22, 2000 runs) the player got past the first Act 3 boss in 105 of the 379 fights it finished itself: 27.7 in 100, give or take 4.6. Counting every arrival at that boss, including fights where the referee lost its place and a stand-in played on, it is 105 of 449: 23.4 in 100, give or take 4.0; the stand-in played on in 70 of those 449 arrivals. The January rule says 35 or more in 100 means continue and under 32 means stop; in between, one more test. The reading today is under the stop line.

**Disk.** 1625 GB free of 1863 GB.

**Open alerts.** train.txt (changed 2026-11-28).

## Since the last check

Since the check of 2026-11-28 10:00Z:
- Nothing new.

## Repairs

- Nothing needed repair.

## The figures

| figure | value |
| --- | --- |
| colour | RED |
| checked | 2026-11-29 10:00Z |
| runner status age (s) | None |
| runner processes | 2 |
| runner job now | unknown |
| jobs finished, last 24 h | 2 |
| failed jobs / steps, last 24 h | 0 / 0 |
| kinds backing off | none |
| last tree checked out | a18407c |
| practice loop processes | 2 |
| practice loop running since | 2026-11-21 13:53Z |
| practice loop log age (s) | 714 |
| newest daily summary | 2026-11-28: 13712 fights, 19.7 h played, 4.3 h waited |
| fighters promoted in all | 7 |
| newest fighter version | 10 |
| champion generation | 22 |
| newest generation folder | 23 |
| judgements finished | 52 |
| newest weekly test | 2026-11-27T1904 |
| weekly test age (days) | 1.62 |
| next weekly test due | 2026-12-04 19:03Z |
| test running now | no |
| door passes, player-finished | 105 of 379, 27.7 in 100, give or take 4.6 |
| door passes, all arrivals | 105 of 449, 23.4 in 100, give or take 4.0 |
| lost-track arrivals | 70 of 449, 15.6 in 100, give or take 3.4 |
| disk free (GB) | 1624.7 |
| lock-file lines | gym-loop (12 minutes) |
| open alert files | 1 |
