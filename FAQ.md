# FAQ

## Can the feeder and reader run on the same machine?

Yes. The combined sample uses port 120 for the feeder and 119 for the reader. Point the reader's spool/post entries at the actual feeder address and port; the sample uses a local header-only feed. Replace all example hostnames and bind options for your site. See [Feeder setup](Feeder-Setup) and [Reader setup](Reader-Setup).

## Does the feeder process `newgroup` and `rmgroup` controls?

No. The feeder handles transit and history; the reader processes control messages and maintains the active database. If the feeder assigns article numbers, arrange for a reader on that host or synchronize its active file with `dsyncgroups`.

## Can a reader take multiple feeds?

Only with care. Without Xref-slave mode, use one feed. Xref-slave mode can tolerate duplicate feeds that share the same Xref source, but duplicate control messages can run more than once; the reader documentation recommends no more than three redundant feeds. For multiple upstream feeds, a feeder in front of the reader can handle duplicates.

## Why does changing `PREFIX` not move runtime configuration?

`PREFIX` changes where files are installed, but the programs retain their compiled default configuration path. Point startup at the intended `diablo.config` with `-C` or `DIABLO_CONFIG_PATH`, and set `path_home` in that file.

## Does `dexpireover` expire article bodies?

No. It expires reader overview records. Feeder article storage is managed by `dexpire`; a reader's body cache has its own cleanup policy. See [Expiry and history](Expiry-and-History).

## Why are cancels refused, or Cancel-Lock tests skipped?

The default `readercanlock require-auth` withdraws only articles that carry a Cancel-Lock, and only for a cancel with the matching Cancel-Key; an article without a lock is not withdrawn. A build without libcanlock cannot verify keys and refuses cancels in the safe modes. Some tests require that library; see [Cancel-Lock](Cancel-Lock).

## Is `README.DGP` a guide to a working feature?

No. The file labels DGP as experimental and not implemented.

Sources: `samples/feeder+reader/README:1-10`, `README.SERVER:17-34`, `README.READER:22-30,157-207`, `README.md:383-405`, `man/dexpireover.8:66-94`, `samples/diablo.config:599-625`, `README.DGP:1-8`.
