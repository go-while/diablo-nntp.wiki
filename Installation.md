# Installation

## Choose a build path

The project uses GNU Make on Linux and illumos. FreeBSD supports its native BSD Make as well as GNU Make. Traditional Solaris Make is not supported; use `gmake` on illumos. The checked-in `lib/vendor.h` enables optional features, so first compare those choices with the libraries available on the target system.

Core development dependencies are a C compiler, OpenSSL headers/libraries and zlib headers/libraries. Berkeley DB 1.85-compatible files are needed only when `DB_ENABLED` or `REJECT_DB` is enabled. RADIUS development files are needed when `RADIUS_ENABLED` is enabled. The default header enables RADIUS; on Linux, either provide a compatible library or disable it before building. Cancel-Lock support requires libcanlock 3.3.0 or later; see [Cancel-Lock](Cancel-Lock) before building without it.

Typical build commands are:

```sh
# Linux (GNU Make), or FreeBSD's native BSD Make
make -j4

# illumos, or FreeBSD with GNU Make
gmake -j4
```

Consult `README.md` for platform-specific package names. They vary between distributions and repositories.

## Install and configure

Create the `news` user and group before a live install. The default prefix is `/news`; a standard install places binaries in `dbin`, configuration and active files under the prefix, maintenance scripts in `adm`, and runtime data under paths such as `spool`, `dqueue`, `run` and `log`. Mount any separate storage filesystems before installing and ensure the mount points are owned appropriately.

Run the install target with the permissions needed to set ownership:

```sh
make install       # GNU Make or FreeBSD BSD Make
gmake install      # illumos or FreeBSD GNU Make
```

Configuration files are copied as real files only when absent; an install does not replace an existing site configuration. The installer creates an empty `dactive.kp`. Files are normally installed with restrictive modes because reader access configuration can contain credentials. Review permissions after upgrades, especially for files created by older installs. `bininstall` updates executables, samples, scripts and manuals without creating configuration files.

`PREFIX` changes the install destination, not the programs' compiled-in default configuration path. For a non-default prefix, point startup at that site's `diablo.config` with `-C` or `DIABLO_CONFIG_PATH`, and set `path_home` in the configuration. `DESTDIR` stages an install for packaging and intentionally skips ownership changes:

```sh
gmake PREFIX=/news DESTDIR=/tmp/diablo-stage install
```

Start from one of `samples/feeder`, `samples/reader` or `samples/feeder+reader`, then edit the copy for your site. Do not expose the sample access rules or placeholder hostnames unchanged.

Sources: `README.md:21-63,330-411`, `INSTALL:81-153`, `lib/vendor.h:82-98`, `install-portable.sh:49-132`.
