# Feeder setup

The transit feeder (`diablo`) accepts incoming peer feeds, uses its history database to recognize duplicate articles, stores accepted articles in spool objects and queues them for outgoing feeds. It is not a general-purpose reader and does not execute reader control messages. Choose `samples/feeder` for a transit-only machine or `samples/feeder+reader` when both daemons will run on one host.

## Configure peers and routing

Start with `diablo.config` and set `path_home` and the storage paths for the site. A transit-only sample has `active off`; the feeder does not normally need an active database just to relay articles. If the feeder is to assign article numbers and master `Xref:` headers, enable its active-file mode deliberately. The feeder+reader sample sets `active on` and `activedrop on`, so the feeder generates `Xref:` lines and drops articles not found in the active file. The feeder does not process newgroup/rmgroup control messages, so its active file then needs a reader on the same host or a separate synchronization process such as `dsyncgroups`.

In `dnewsfeeds`, each `label` defines a feed. `inhost` lists peers allowed to connect under that label; outbound selection rules such as `addgroup`, `delgroup`, `alias`, `filter` and `headfeed` determine what is sent and how. Replace the sample names with the real peer names and verify that inbound and outbound policy matches the intended topology before listening on a network interface.

For a combined feeder and reader, the sample binds the feeder to port 120 and leaves port 119 for the reader. Its internal reader feed is a realtime header feed. `dserver.hosts` points the reader at the feeder as both a spool (`s`) and posting (`o`) server. The names and ports must agree with the actual bind settings. A header-only feed must include a `Bytes:` header and carry control-message bodies in full; Diablo's `headfeed` mode is intended for this topology.

## Plan spool objects and queues

`dspool.ctl` divides storage into spool objects and metaspools. A spool's path and `spooldirs` layout must not be changed after articles have been written there. `keeptime`, `minfree` and `maxsize` are policy inputs to expiration. `minfree` and `maxsize` are sizes in KB (a plain number) and also accept `m` and `g` suffixes, as the sample's `1g` does; `keeptime` is in seconds, or with a `d`, `h` or `m` suffix for days, hours or minutes; size and age targets should be chosen for your own capacity and traffic. Do not remove or edit article spool files directly: use `dexpire` so the history database remains consistent. See [Expiry and history](Expiry-and-History).

`dspoolout` sequences outgoing queue files and starts `dnewslink` workers. The sample crontab runs it every five minutes. Keep the schedule, per-feed queue limits (the `maxqueue` option in `dnewsfeeds`; the legacy `dnntpspool.ctl` is used only if present) and realtime choices appropriate to the number and rate of feeds; consult `man/dspoolout.8` before changing them.

Sources: `README.SERVER:6-57,93-111`, `README.READER:155-207,364-413`, `samples/feeder/diablo.config:7-29`, `samples/feeder/dnewsfeeds:36-45`, `samples/feeder+reader/README:1-10`, `samples/feeder+reader/diablo.config:22-43`, `samples/feeder+reader/dnewsfeeds:19-29`, `samples/feeder+reader/dserver.hosts:1-6`, `samples/dspool.ctl:6-55,57-89,94-147`, `man/dspoolout.8:39-69`, `samples/adm/crontab.sample:12-16`.
