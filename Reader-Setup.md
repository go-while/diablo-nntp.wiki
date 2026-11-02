# Reader setup

`dreaderd` serves reader NNTP commands and maintains overview data from an incoming feed. It does not maintain the feeder's article history. A normal feed can provide headers; a header-only feed can also be used, but it must include a `Bytes:` header and send complete bodies for control messages. The reader fetches article bodies through the spool servers configured in `dserver.hosts` and can optionally cache them locally.

## Pick a topology

- **Reader-only:** use one feed unless `dreaderd` runs with `-x xrefhost` (Xref-slave mode). Without `-x`, incoming `Xref:` headers are ignored and article numbers come from the active file; with `-x xrefhost`, an article carrying no `Xref:` entry for that host is dropped for that group. Duplicate feeds are supported only when the readers share the same Xref source and articles are consistent; duplicate control messages can still execute more than once. The documentation recommends no more than three such redundant feeds.
- **Feeder plus reader:** when taking multiple upstream feeds, let the feeder handle history/deduplication and send one internal feed to the reader. If the feeder has the full spool, the reader can use it as its first spool source and may not need its own cache.
- **Reader cache:** a cache-only node serves message-id fetches to other readers and is not itself a user-facing reader or an outgoing feeder.

## Required files and access

The reader needs `diablo.config`, `dactive.kp`, `dreader.access`, `dserver.hosts`, `dexpire.ctl` and (when processing controls) `dcontrol.ctl`; the samples also provide `moderators` and `distrib.pats` files. The installer creates an empty active database, but it does not populate groups. Use the KP tools (`dkp`) or `dsyncgroups` to initialize and maintain it. Edit it by hand only when `dreaderd` (and `diablo`, if it masters article numbers) is completely shut down. `diablo-ctl` does not start `dreaderd` while the file is missing, so create it before the first start (or start once with `diablo-ctl -F start dreaderd`, which skips the startup checks for that one start).

`dreader.access` decides which reader definition applies to a connection. The sample includes permissive examples, including unauthenticated read/post rules; treat them as demonstrations only. Replace them with your intended host, authentication and group policy, and protect the file because it can hold passwords and Cancel-Lock secrets. Hostname access patterns rely on matching forward and reverse DNS; use IP/CIDR patterns when that is the intended policy. Without authentication, the last matching access pattern applies; with authentication, the first matching pattern and auth method applies.

`dserver.hosts` needs at least one spool (`s`) and one outgoing/post (`o`) server. The number of connections grows with the number of servers and reader forks, so make sure remote spools can handle the load. `dreaderd` re-reads its other configuration files (access, control, server-host and the like) automatically when they change; only `diablo.config` needs a reader restart.

Sources: `README.READER:4-64,69-127,220-344,270-274,357-384`, `INSTALL:120-149`, `samples/feeder+reader/README:1-10`, `samples/feeder+reader/diablo.config:22-43`, `samples/feeder+reader/dreader.access:1-26`, `samples/dreader.access:396-463`, `samples/feeder+reader/dserver.hosts:1-6`.
