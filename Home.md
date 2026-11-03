# Diablo operator guide

This wiki turns the public Diablo documentation and sample configuration into an operator-oriented starting point. It describes the current public `main`; options and defaults can change, so check the manuals and configuration files that ship with the version you build.

Diablo has two related services:

- **Feeder (`diablo`)** accepts peer feeds, tracks article history, stores articles and schedules outgoing feeds. It is not a user-facing reader.
- **Reader (`dreaderd`)** serves NNTP readers and maintains overview information. It can fetch article bodies from local or remote spool servers.

You can operate either service alone or run both together. A feeder is the usual place to handle duplicate incoming feeds; a reader-only server normally takes one feed unless it is configured to slave article numbering from a common Xref source.

## Choose a starting point

- [Installation](Installation) — supported build tools, optional libraries, install paths and staging.
- [Feeder setup](Feeder-Setup) — incoming peers, outgoing labels, spool objects and queue processing.
- [Reader setup](Reader-Setup) — reader topology, access rules, overview and spool connections.
- [Operations](Operations) — controller, startup checks, init wrappers, monitoring and scheduled jobs.
- [Expiry and history](Expiry-and-History) — keep spool, history and overview maintenance distinct.
- [Storage on ZFS](Storage-on-ZFS) — how each store writes, suggested datasets and ZFS pitfalls.
- [Cancel-Lock](Cancel-Lock) — verification modes, secrets and `dcanlock`.
- [Testing](Testing) — run the end-to-end suite safely on an isolated machine.
- [FAQ](FAQ) — common topology and configuration questions.
- [Reporting security issues](Reporting-Security-Issues) — directs to the repository policy.

Sample files are examples, not ready-made production policy: replace hostnames, ports, access rules, storage paths and retention values for your site. In particular, protect `dreader.access` and never edit or remove feeder spool files by hand. Read the linked manual pages before changing live data or service settings.

Sources: `README.md:1-19`, `README.SERVER:6-50`, `README.READER:4-16,69-110`, `samples/feeder+reader/README:1-10`.
