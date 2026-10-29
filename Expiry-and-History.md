# Expiry and history

Keep three kinds of state distinct:

- **Feeder spool:** article bodies stored under spool objects. `dexpire` removes old spool directories according to `dspool.ctl` policy and updates history as appropriate.
- **Feeder history:** duplicate/retention records used by the transit service. `dhisexpire` rebuilds this file to discard old entries.
- **Reader overview and active data:** `dexpireover` maintains the reader's overview files and can update its active database. It does not remove article bodies from a remote spool.

Never directly edit or remove feeder article files: history references depend on them. Use the supplied maintenance tools and keep backups before changing retention or rebuilding state.

## Spool expiry

The sample `hourly.expire` invokes `dexpire -a` under a lock. `dexpire` defaults to a non-changing run; use `-n` to preview, and understand the selected `dspool.ctl` targets before applying with `-a`. The `-t` report compares history entries and spool directories. `-o` writes expired message IDs for a later `dexpireover -o` run; configure and schedule both sides together if using that path. The sample crontab runs spool expiration hourly, but its values are examples, not universal retention recommendations.

## History and reader maintenance

The sample `biweekly.atrim` also takes the expiry lock, runs `dhisexpire -a`, then trims the active database. `dhisexpire` rebuilds history; without `-a`, it leaves a `.new` file rather than installing it. The supplied script notes that it should be run manually once after any change so failures are caught before cron relies on it.

For reader systems, `dexpireover -n` is the no-update preview. `dexpireover -a` performs the standard overview expiry and active-number update; `-R -a` rewrites overview data and is scheduled weekly by the sample. `-e` checks a local spool, while `-o` consumes the expired-ID list from `dexpire -o`; these are alternative methods. Read the manual carefully before using group deletion (`-O`) or interrupting a rewrite.

Sources: `README.SERVER:52-58`, `man/dexpire.8:65-120,126-140`, `man/dhisexpire.8:48-80,100-112`, `man/dexpireover.8:66-94,114-120,167-194,248-250`, `samples/adm/hourly.expire:3-9,27-29`, `samples/adm/biweekly.atrim:3-8,35-47`, `samples/adm/daily.reader:27-39`, `samples/adm/weekly.reader:24-28`, `samples/adm/crontab.sample:12-27`.
