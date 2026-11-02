# Testing

The end-to-end suite builds temporary Diablo sites, starts real processes and speaks NNTP over TCP. Use an isolated test machine, not a live news server: tests run daemons as the current user and a past `diablo-ctl` bug (fixed in jrehmer/diablo-nntp#31) stopped the live daemons of the same user.

Build Diablo first, install Go 1.26 or later, and ensure a `news` user and group exist. The optional features are `#undef` as shipped and `./configure` sets them from the host's libraries — so on Linux `./configure` enables RADIUS via radcli if it is installed; use `./configure --without-radius` to keep it off. Then, from the source tree:

```sh
./configure
make
cd tests/e2e
DIABLO_BIN=$PWD/../../dbin go test ./...
```

Run as an ordinary user or as `news`, not root. Without `DIABLO_BIN`, the tests skip. `NNTP_TEST_DEADLINE` bounds blocking operations; its default is 60 seconds. Some tests depend on optional programs/libraries or platform features and skip when unavailable, so read the test output rather than treating every successful run as full feature coverage.

Linux supports the test peer source address `127.0.0.2` on loopback. On FreeBSD/macOS or illumos, add that loopback alias first using the commands in `tests/e2e/README.md`. The optional `ci/build-on-host` helper installs packages, creates the `news` account and builds. It needs root, modifies the host, and runs `./configure` in its copy, which sets `lib/vendor.h` from the libraries it finds (zlib, libcanlock, Berkeley DB, cdb, PAM, LDAP, Perl, RADIUS); `E2E_NO_CANLOCK=1` passes `--without-canlock`. Run it as root from a throwaway copy of the source tree on a throwaway test machine, and read the script first.

Sources: `tests/e2e/README.md:1-17,162-215`, `tests/e2e/go.mod:1-3`, `tests/e2e/ci/build-on-host:1-16`.
