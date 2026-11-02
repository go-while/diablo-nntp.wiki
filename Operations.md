# Operations

Use the installed `adm/diablo-ctl` controller for routine daemon management rather than signaling processes by name. It supports `start`, `stop`, `restart`, `status` and `check`, with optional selection of `diablo`, `dreaderd` or `all`. Without a daemon name, it acts on the `DIABLO_DAEMONS` list in `diablo-ctl.conf` (sample default: `diablo` only). For example:

```sh
/news/adm/diablo-ctl check
/news/adm/diablo-ctl status
/news/adm/diablo-ctl start diablo
```

The default prefix is `/news`; use `-C <prefix>/diablo.config` for a different site. `diablo-ctl.conf` supplies daemon options and other settings. It is read from the file named with `-f` or, when present, from `<path_home>/diablo-ctl.conf`. It is sourced by `/bin/sh`, so keep it owned by root and not writable by others. Put daemon options in that file, not in the init wrapper. The sample's options contain example hostnames and ports; in particular its feeder `-P 435` overrides the combined sample's `feederbindport 120`, so replace them and make sure the reader's `dserver.hosts` agrees with the ports actually in use.

Before starting, the controller checks configured mount points, the active file required by the selected daemon, optional age limits, optional unclean-shutdown conditions, and (when enabled) that the feeder history exists. The matching `diablo-ctl.conf` settings are `DIABLO_MOUNTS`, `DIABLO_ACTIVE_MAXAGE`, `DIABLO_MAX_DOWNTIME` and `DIABLO_REQUIRE_HISTORY`. `check` runs these checks without starting anything. `-F` bypasses them for one start. Do not turn them off for good (`DIABLO_PREFLIGHT="no"` in `diablo-ctl.conf`) just to work around a missing mount or stale data file. Read the reported reason and correct the underlying site state first.

The `samples/init` directory contains systemd, FreeBSD rc.d, SMF and SysV wrappers. They call `diablo-ctl`; for a non-default prefix, adapt their paths and pass `-C <prefix>/diablo.config` to `diablo-ctl` (for example in the ExecStart line, `diablo_flags` in `rc.conf`, or `DIABLO_CTL_OPTS`). When both daemons run on one host, the sample starts the feeder first and stops the reader first.

The sample news-user crontab handles queue processing, spool expiration, log rotation and history trimming. Every job except `dspoolout` runs under `dbin/djoblog`, which writes the job's output to `<path_log>/<job>.log` (for example `hourly.expire.log`) with a time stamp on every line, starts and ends it with a BEGIN and an END line that carries the exit status, and can log to syslog instead with `djoblog -s`. `daily.atrim` rotates these job logs together with the logs the daemons write themselves; those can be rotated while the daemons run. Reader-specific overview/cache jobs are commented until needed. Review paths, schedule and retention before installing it. For live feeder control, `dicmd status` reports daemon state; `pause`/`go` bracket operations that need the feeder to stop accepting connections (`pause` also releases the history file for the history cleaning run), and `exit` shuts it down cleanly. Check syslog and the configured log files after startup and after scheduled jobs.

Sources: `samples/adm/diablo-ctl:3-43`, `samples/adm/diablo-ctl.conf:1-11,13-66`, `samples/init/README:3-21,45-83`, `INSTALL:151-160,169-173`, `samples/adm/crontab.sample:1-42`, `man/dicmd.8:19-85`, `man/djoblog.8:1-76`, `samples/adm/daily.atrim:26-40`.
