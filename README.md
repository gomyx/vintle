# vintle: a cron expression validator CLI

vintle is a cron expression validator CLI that checks schedule strings before they reach a server, explains them in words, and lists the next times they will fire. A crontab with a typo usually fails silently: the daemon skips the line or runs it at a time nobody meant. vintle turns that into a visible error at the moment you write it.

## Install

Build from a checkout with Go 1.22 or newer:

```sh
go build -o vintle ./cmd/vintle
install -m 0755 vintle /usr/local/bin/
```

The result is one static binary with no runtime dependencies and no configuration file.

## Usage

Quote the expression so your shell does not expand the asterisks.

```sh
$ vintle check "*/15 9-17 * * MON-FRI"
ok  every 15 minutes, 09:00 to 17:59, Monday through Friday

$ vintle check "0 24 * * *"
error: hour field: 24 is out of range (0-23)
       0 24 * * *
         ^^
```

Preview upcoming runs in a named time zone:

```sh
$ vintle next "30 2 * * 0" --tz Europe/Berlin --count 3
```

Validate an entire crontab, including environment assignments and comments:

```sh
vintle file /etc/cron.d/backups --system
```

The `--system` switch expects a user name between the schedule and the command, which is the layout used under `/etc/cron.d` but not in a personal crontab.

## Flags

| Flag | Applies to | Meaning |
|---|---|---|
| `--dialect NAME` | all | `posix` (5 fields, default), `seconds` (6 fields), or `quartz` (6 or 7 fields, accepts `?`, `L`, `W`, `#`) |
| `--tz ZONE` | next | IANA zone used to compute fire times; default is UTC |
| `--count N` | next | number of fire times, 1 to 500, default 5 |
| `--from TIME` | next | RFC 3339 starting instant instead of now |
| `--system` | file | crontab lines carry a user column |
| `--format json` | all | machine readable report |
| `--strict` | check, file | promote warnings to failures |

## Warnings

Some expressions are legal and still suspicious. vintle warns when both day-of-month and day-of-week are restricted, because classic cron runs the job when either one matches. It warns about `*/7` in the minute field, since the gap between :56 and :00 is four minutes. It also warns when a date can never occur, such as `0 0 30 2 *`.

## Exit codes

- `0` every expression parsed and no warning was promoted
- `1` at least one expression is invalid
- `2` bad command line usage or an unreadable file
- `3` warnings were found while `--strict` was set

## Nicknames

`@hourly`, `@daily`, `@weekly`, `@monthly` and `@yearly` are accepted in the posix dialect. `@reboot` is reported as valid but has no fire times, so `next` refuses it with exit code 2.

## Limitations

vintle does not run anything and does not read the state of a cron daemon. Dialects differ in small ways, and vintle follows Vixie cron behavior for `posix`; BusyBox ignores some step syntax on ranges that vintle accepts. Systemd `OnCalendar` expressions and cloud provider formats with a year field other than Quartz are out of scope. Daylight saving transitions are computed from the zone database compiled into the binary, so rebuild after a government changes its clocks.

## License

MIT.

## Editor and hook use

Passing `-` to `file` reads from standard input, so you can check a crontab before installing it:

```sh
crontab -l | vintle file -
```

To guard a repository, call `vintle file` from a pre-commit hook on any path ending in `.cron`. Findings are printed as `path:line:column`, a form most editors turn into a clickable jump. Set `NO_COLOR` to disable highlighting of the caret line.
