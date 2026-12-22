# How local clock changes affect scheduled jobs

Twice a year many regions move their clocks, and a schedule written in local time meets an hour that either happens twice or not at all. This page explains what vintle predicts in each case and how to avoid the question entirely.

## The two shapes of trouble

When clocks spring forward, a stretch of local time never exists. In most of the European Union the reading jumps from 01:59 straight to 03:00, so nothing can match 02:15 that night. When clocks fall back, the reading returns from 02:59 to 02:00 and every minute in that hour occurs a second time with a different UTC offset.

## Fixed jobs and wildcard jobs

Under the `vixie` policy the outcome depends on how the line is written. A line such as `15 2 * * *` names one moment per day. Its author plainly wants one run per day, so vintle reports exactly one: at 03:00 in spring if 02:15 was skipped, and on the first 02:15 in autumn.

A line such as `*/10 * * * *` means "keep doing this as time passes". Real time keeps passing during the repeated hour, so the job runs through both copies. In spring it simply has no opportunities inside the gap and gets no make-up run.

## Comparing policies

| Situation | `vixie` | `literal` |
|---|---|---|
| fixed job, skipped minute | runs after the gap | does not run |
| fixed job, repeated minute | once | twice |
| wildcard job, repeated hour | both passes | both passes |

## Other schedulers

Your platform may not behave like either column. Some managed schedulers only offer UTC. Some application libraries run a repeated job twice. The Kubernetes controller relies on its own cron library, whose transition behavior has differed between versions. Read the documentation for the system that will execute the job and pass the matching `--dst` value.

## Large and unusual shifts

Not every change is one hour. Lord Howe Island moves by thirty minutes. Samoa once removed an entire calendar day when it crossed the date line. vintle searches up to three hours for the end of a gap and reports an error beyond that, because guessing would be worse than saying nothing.

## Avoiding the problem

The simplest remedy is to schedule in UTC, where no hour is ever missing or doubled. If the job must follow office hours, keep it away from the window between midnight and 04:00, where nearly all transitions occur. Santiago is a notable exception with a change at midnight, so check your own zone:

```sh
vintle next "0 0 * * *" --tz America/Santiago --from 2027-04-01T00:00:00Z --count 6
```

Whatever the schedule, a job that moves money or sends mail should be safe to run twice. Record the business date it has processed and refuse to process that date again. Then a clock change, a manual rerun and a restarted host are all harmless for the same reason.

## When rules change

Governments sometimes announce new transition dates with only weeks of notice. Predictions for future months are only as current as the zone data built into your copy of vintle. Run `vintle version` to see which tzdata release it carries, and rebuild when your region is affected.
