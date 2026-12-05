# Spireline status: AMBER (2026-12-05 10:00Z)

Written by the daily health check from the machine's own files. It plays nothing: it reads, restarts the practice loop if that is down, and publishes this page.

**In short.** AMBER: worth a look, but the machine is working.

- AMBER: an alert still stands: gym-plateau.txt (see Open alerts below; a file is removed by hand after reading it, except gym-plateau.txt, which the practice loop removes itself at its next promotion)

**The lab runner** (the scheduler that runs the judge and the weekly test) is working: it last reported under two minutes ago and is idle. In the last day it finished 25 jobs; none failed. 22 judgement(s) were paused by the practice loop's night window (03:10 to 03:45Z) and taken up again 45 minutes later; that is a pause, not a failure.

**The practice loop** (the loop that plays fights to train the fighter) is running (since 2026-11-21 13:53Z). Its newest daily summary, for 2026-12-04, says it played 12,378 fights: 18.7 hours playing, 5.3 hours waiting (it waits while the judge or the weekly test holds the machine). Its log last wrote 9 minutes ago. 7 fighter versions have been promoted in all; the newest is v10 (2026-11-28).

**The whole-run judge** (the test that decides whether a new fighter is kept) has the champion at generation 22 (promoted 2026-11-25); the newest generation folder is gen23. It has finished 53 judgements in all; the last, on 2026-12-05, was rejected for candidate-fight-v10 on 800 paired runs.

**The weekly real-game test** last ran on 2026-12-04 (it began 2026-12-04 19:06Z and finished 2026-12-04 21:33Z). The next is due 2026-12-11, in 6.4 days.

**Getting past the first Act 3 boss.** In the newest finished test (2026-12-04, generation 22, 500 runs) the player got past the first Act 3 boss in 20 of the 89 fights it finished itself: 22.5 in 100, give or take 8.8. Counting every arrival at that boss, including fights where the referee lost its place and a stand-in played on, it is 20 of 108: 18.5 in 100, give or take 7.5; the stand-in played on in 19 of those 108 arrivals. The January rule says 35 or more in 100 means continue and under 32 means stop; in between, one more test. The reading today is under the stop line.

**Disk.** 1624 GB free of 1863 GB.

**Open alerts.** gym-plateau.txt (changed 2026-12-05).

## Since the last check

Since the check of 2026-12-05 05:46Z:
- The whole-run judge finished a judgement on candidate-fight-v10 (2026-12-05 08:05Z): rejected, 800 paired runs.

## Repairs

- Nothing needed repair.

## The figures

| figure | value |
| --- | --- |
| colour | AMBER |
| checked | 2026-12-05 10:00Z |
| runner status age (s) | 3 |
| runner processes | 2 |
| runner job now | - (None) |
| jobs finished, last 24 h | 25 |
| failed jobs / steps, last 24 h | 0 / 0 |
| paused for the night window, last 24 h | 22 |
| kinds backing off | none |
| last tree checked out | 2ed62ee |
| practice loop processes | 2 |
| practice loop running since | 2026-11-21 13:53Z |
| practice loop log age (s) | 536 |
| newest daily summary | 2026-12-04: 12378 fights, 18.7 h played, 5.3 h waited |
| fighters promoted in all | 7 |
| newest fighter version | 10 |
| champion generation | 22 |
| newest generation folder | 23 |
| judgements finished | 53 |
| newest weekly test | 2026-12-04T1906 |
| weekly test age (days) | 0.62 |
| next weekly test due | 2026-12-11 19:03Z |
| test running now | no |
| door passes, player-finished | 20 of 89, 22.5 in 100, give or take 8.8 |
| door passes, all arrivals | 20 of 108, 18.5 in 100, give or take 7.5 |
| lost-track arrivals | 19 of 108, 17.6 in 100, give or take 7.3 |
| disk free (GB) | 1624.3 |
| lock-file lines | gym-loop (9 minutes) |
| open alert files | 1 |
