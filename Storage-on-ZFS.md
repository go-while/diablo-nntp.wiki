# Storage on ZFS

This page describes how Diablo writes its data and suggests a ZFS layout to start from. None of the values below has been benchmarked. Treat them as starting points and measure them on your own load.

## How Diablo writes

- **Spool.** Articles are not stored one per file. Each incoming feed connection appends articles to its own spool file, `<spool object>/[N.xx/]D.<slot>/B.<iter>`, and holds an exclusive `fcntl` lock on it while it does. The spool object path comes from `dspool.ctl` (default `path_spool/P.nn`; an absolute path is allowed). Each `D.` directory covers 10 minutes. A spool file takes no more appends once it reaches 1 GB. Each article is a 24-byte header, the article and a NUL byte. With `compresslvl` set, the article is stored as a gzip member.
- **Spool reads.** The feeder serving `ARTICLE` to readers and `dnewslink` sending outgoing feeds both `mmap` the article's byte range. Compressed articles are read with `pread` and inflated in memory. A `dreaderd` with `localspool=` in `dserver.hosts` reads the range with `read()`.
- **Spool expiry.** `dexpire` deletes whole `D.` directories, oldest first, until the `dspool.ctl` targets are met. It never deletes the newest one. Nothing in the spool is rewritten in place.
- **History (`dhistory`).** A hash table of 4-byte slots (`hsize` entries; 16 MB for the sample's `hsize 4m`), followed by 28-byte records. The running feeder maps the table with `mmap`, appends each record with `pwrite` and updates its slot with a 4-byte `pwrite`. Lookups follow the chain with 28-byte `pread`s. Fast mode, which keeps the table in memory and writes it back on close, is used only by offline tools such as `dhisexpire` and `diload -f`.
- **Overview (`path_group`).** Each group has an `over.*` index of 32-byte records, used as a ring that `dexpireover` resizes, and `data.*` files of appended header text, 256 articles per file by default (`e` in `dexpire.ctl`). Both live in the same directories. Each article costs one 32-byte `pwrite` to the index and one append to a data file. Readers map the whole index and read data through windows of up to 1 MB.
- **Active file (`dactive.kp`).** A text file read through `mmap`. A changed record of the same length is rewritten in place with `pwrite`; otherwise a new record is appended. Once more than 128 records have been appended since the last sort, the file is re-sorted in place by rewriting an 8-byte sort field in every record.
- **Outgoing queues (`path_dqueue`).** One short text line per article per feed, appended, then read by `dnewslink`.
- **Reader article cache (`path_cache`).** One file per cached article. `dexpirecache` removes the least recently accessed files first, by access time.

Diablo does not `fsync` articles, history records or overview. It calls `fsync` only when it creates `dhistory`, creates a group's overview index, or creates or grows the reader's `cache.hits`.

## Suggested datasets

Give each store its own dataset. The defaults put spool, overview and cache under `path_home/spool`, so datasets mounted there need no configuration change. `path_db` (`dhistory`, `dactive.kp` and the feeder's cache files) defaults to `path_home` itself. To give it a dataset of its own, set `path_db` in `diablo.config` and move the files there with both daemons stopped. Separate spool objects can also sit on separate datasets, for example text and binaries with different settings.

| Data | Location | recordsize | Why |
| --- | --- | --- | --- |
| Spool, transit only | `path_spool` or spool object `path` | 1M | Large appends; space comes back by deleting whole files. |
| Spool that serves readers | same | 128K | ZFS reads and checksums a whole record, so a 4 KB article read from a 1M record costs up to 1 MB of disk reads. |
| History, active file | `path_db` | 16K | Each 4-byte slot update dirties a whole record, which is rewritten at the next transaction group. Smaller records rewrite less. |
| Overview | `path_group` | 32K | Small random index writes and text appends share directories, so one value has to serve both. |
| Outgoing queues | `path_dqueue` | default | Small, short-lived text files. |
| Reader cache | `path_cache` | default | Needs access times (see below). |

recordsize only applies to files created after it is set, so choose it before loading data.

```sh
# Pool created with ashift=12, ideally with a mirrored special vdev.
zfs create -o mountpoint=/news -o atime=off -o compression=lz4 \
    -o xattr=sa -o dnodesize=auto tank/news
zfs create tank/news/spool
zfs create -o recordsize=1M -o quota=<size> tank/news/spool/news   # 128K if it serves readers
zfs create -o recordsize=32K -o special_small_blocks=32K tank/news/spool/group
zfs create -o atime=on -o relatime=on tank/news/spool/cache
zfs create tank/news/dqueue
zfs create -o recordsize=16K -o special_small_blocks=16K tank/news/db   # with path_db %s/db
```

**Special vdev.** Blocks no larger than `special_small_blocks` go to the special vdev. Setting it equal to the dataset's recordsize puts all of that dataset's data there, which suits `path_db` and `path_group`. Leave it at 0 on the spool. The special vdev holds pool metadata, so losing it loses the pool: always mirror it. When it fills, new blocks go to the normal vdevs.

**Compression.** `lz4` costs little and gives up quickly on yEnc and other binary data. Overview text compresses well; try `zstd` on `path_group`. With ZFS compression on, Diablo's own `compresslvl` and `dexpireover -z` add CPU work for little gain. `dexpireover -z` data files are also decompressed into `/tmp` each time a reader opens them.

**sync, SLOG, L2ARC.** Apart from the rare `fsync` calls above, Diablo makes no synchronous writes, so a SLOG does nothing and `sync=disabled` gains nothing; leave `sync=standard`. After a crash, ZFS returns to the last committed transaction group (by default up to about 5 seconds old). Spool, history and overview on one pool come back at the same point in time, but articles accepted in those last seconds are lost, and their peers were already told they were accepted. L2ARC can help a reader whose recent overview and articles do not fit in memory.

## Pitfalls

- **Snapshots of the spool.** A snapshot keeps the blocks of deleted spool files. `dexpire` then sees no space come back and keeps deleting directories, down to the newest one. Do not keep snapshots of the spool dataset.
- **Shared pool space.** `minfree` is checked with `statfs`, which on ZFS reports pool free space unless the dataset has a `quota`. Give the spool a quota so other datasets cannot eat into it. `maxsize` adds up file sizes, so with compression it limits uncompressed bytes.
- **Delayed free space.** Freed space can take a transaction group to show in `statfs`. If `dexpire` removes more than it should, `dexpire -s` syncs and waits before each space check.
- **atime on the reader cache.** `dexpirecache` picks files by access time. With `atime=off` it removes in write order instead of least recently used. Use `atime=on relatime=on` on `path_cache`.
- **mmap and the ARC.** On Linux, `read()` is served from the ARC, but `mmap`ped files are also kept in the page cache, so spool, history, overview and active data can be cached twice. Leave room for the page cache when you set `zfs_arc_max`. `primarycache=metadata` on `path_group` avoids the double copy at the cost of ARC hits; measure it before keeping it.
- **Preallocation does nothing.** On Linux, `dreaderd` preallocates overview files with `fallocate()`. OpenZFS accepts the call but reserves no blocks: a copy-on-write file system cannot allocate in place. recordsize is the only control over overview fragmentation; the weekly `dexpireover -R` rewrites the data files, which lays them out again.

## What to measure

- Feeder: accepted articles per second and MB/s with `dexpire` running, for spool recordsize 128K and 1M, compression off and `lz4`. `zpool iostat -r` shows the request sizes the disks see.
- Spool serving readers: `ARTICLE` by Message-ID latency, with a cold and a warm ARC, for each candidate recordsize.
- Overview: `XOVER` over large ranges, cold, with and without the special vdev and `zstd`.
- History: `dbin/dhisbench` without `-F`, since the running feeder does not use fast mode.
- Caching: ARC hit ratio (`arcstat`) against the working set, with `primarycache` set to `all` and to `metadata` on the mapped datasets.

Sources: `lib/defs.h:451-461,590`, `lib/spool.c:74-115,145-188`, `util/diablo.c:4716-4980,5106-5200`, `util/dnewslink.c:3929-3982`, `dreaderd/spool.c:186-213`, `lib/history.c:315-370,620-760`, `dreaderd/group.c:745-790,1075-1080`, `lib/kpdb.c:1-50,98`, `dreaderd/filealloc.c`, `util/dexpire.c:534-620,1406-1435`, `man/dexpirecache.8:35-39`, `samples/dspool.ctl:25-90`, `samples/dexpire.ctl:21-43`, `samples/diablo.config:28-75,155-167`.
