# Installation

## Choose a build path

The project uses GNU Make on Linux and illumos. FreeBSD supports its native BSD Make as well as GNU Make. Traditional Solaris Make is not supported; use `gmake` on illumos. The optional features in `lib/vendor.h` are all `#undef` as shipped; `./configure` detects the libraries on the target system and turns the matching ones on.

Core development dependencies are a C compiler, OpenSSL headers/libraries and zlib headers/libraries. The optional features are all `#undef` in `lib/vendor.h` as shipped; `./configure` turns them on where it finds the library. Berkeley DB 1.85-compatible files are needed only if `./configure` enables `DB_ENABLED`/`REJECT_DB`, so a default build does not need them. RADIUS uses radcli on Linux and libradius on FreeBSD/SmartOS, enabled by `./configure` where a RADIUS library is found (`--with-radcli` forces radcli). Cancel-Lock support requires libcanlock 3.3.0 or later; see [Cancel-Lock](Cancel-Lock) before building without it.

Run `./configure` first: it detects the optional libraries and writes `config.mk`, and `make` refuses to build until it has run. Force a choice with `--with-NAME`/`--without-NAME`, or use `./configure -n` to report what it would do without writing anything (run `make clean` after changing the configuration). Then build:

```sh
./configure

# Linux (GNU Make), or FreeBSD's native BSD Make
make -j4

# illumos, or FreeBSD with GNU Make
gmake -j4
```

Consult `README.md` for platform-specific package names and the full `./configure` option list. They vary between distributions and repositories.

## Install and configure

Create the `news` user and group before a live install. The default prefix is `/news`; a standard install places binaries in `dbin`, configuration and active files under the prefix, maintenance scripts in `adm`, and runtime data under paths such as `spool`, `dqueue`, `run` and `log`. Mount any separate storage filesystems before installing and ensure the mount points are owned appropriately.

Run the install target with the permissions needed to set ownership:

```sh
make install       # GNU Make or FreeBSD BSD Make
gmake install      # illumos or FreeBSD GNU Make
```

Configuration files are copied as real files only when absent; an install does not replace an existing site configuration. The installer creates an empty `dactive.kp`. Files are normally installed with restrictive modes because reader access configuration can contain credentials: configuration files are 0640, the reader's cache files 0600, logs and `dreaderd.status` 0640, and the log and run directories 0750. Review permissions after upgrades, especially for files created by older installs; an existing file keeps its mode. `bininstall` updates executables, samples, scripts and manuals without creating configuration files; a differing `adm` file is kept and the new one written alongside as `.new`.

`PREFIX` changes the install destination, not the programs' compiled-in default configuration path. For a non-default prefix, point startup at that site's `diablo.config` with `-C` or `DIABLO_CONFIG_PATH`, and set `path_home` in the configuration. `DESTDIR` (which must be an absolute path) stages an install for packaging and intentionally skips ownership changes:

```sh
gmake PREFIX=/news DESTDIR=/tmp/diablo-stage install
```

Start from one of `samples/feeder`, `samples/reader` or `samples/feeder+reader`, then edit the copy for your site. Do not expose the sample access rules or placeholder hostnames unchanged.

**Upgrading:** from release 1.13 or earlier, `INSTALL` recommends wiping and reinstalling, including the history file and spool. From a later release you can install over the previous one (back up first). `dreader.hosts` is no longer valid; reader configuration is read from `dreader.access`.

Sources: `README.md:21-63,330-411`, `INSTALL:81-153,164-176`, `lib/vendor.h:82-98`, `install-portable.sh:49-132`.
