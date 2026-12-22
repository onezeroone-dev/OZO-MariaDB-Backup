# Status: resume here

Last handoff: 2026-12-21 (Debian package tests added 2026-12-22; 2.1.0 prepared 2026-12-22)

**Contesta's official pre-release run (2026-12-22): Green.** unit 87/87, RPM EL9+EL10 46 PASS, Debian 49/49 with and without OZO_DEBBUILD_PY; mutants CT-M1 to CT-M3 killed, CT-M4 (licence) survived. `dpkg-parsechangelog` and `rpmspec -P` clean; built packages report 2.1.0 and GPL-3.0-only. Commela (final wording) and Lawra (licence switch, LICENSE hash checked against a gnu.org capture) reviewed the same day: no blockers.

## 2026-12-22: version 2.1.0 prepared; **released 2026-12-22** ([v2.1.0](https://github.com/onezeroone-dev/OZO-MariaDB-Backup/releases/tag/v2.1.0), PR #7, a68229c)

Linny prepared 2.1.0 on `development` (uncommitted until the consultant
commits; no merge or tag yet). Approved by the human: Debian 13 package as the
new feature, with the central `ozo-rpmbuild.py` move and the README work
riding along, and the **licence switch to GPL-3.0-only** (past releases keep
GPL-2.0-only). Changed: `LICENSE` (unmodified GPL-3.0 text, sha256
`3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986`), script
header and SPDX line, spec `License:` and `%changelog`, `debian/copyright`
(`License: GPL-3`), `debian/changelog` (2.1.0, trixie), CHANGELOG (2.1.0,
2026-12-22), README License section, version 2.1.0 everywhere. **rpmlint:**
EL10's 2.8.0 accepts `GPL-3.0-only`; EL9's 1.11 warns `invalid-license
GPL-3.0-only`, a warning only (exit 0, the build goes on), so no filter
(same as OZO-OneZeroOne-Release). This supersedes step 0b's GPL-2.0-only
warning. **Verified** 2026-12-22 on ozo-lab-alma10: unit 87/87; RPM package
test exit 0 (46 PASS, EL10 and EL9); unsigned EL9 build with
`ozo-rpmbuild.py` in `almalinux:9`, exit 0; Debian package test 49/49 with
and without `OZO_DEBBUILD_PY`. **Next:** Commela's final README pass (the
"coming" Debian callouts), then commit, merge-release v2.1.0, and the human
builds and signs the RPMs and DEB.

Version **2.0.0** was released on 2026-12-07 ([v2.0.0](https://github.com/onezeroone-dev/OZO-MariaDB-Backup/releases/tag/v2.0.0); PR #5, 049796b). It
was prepared as 1.1.0; the human renumbered it 2.0.0 on 2026-12-07 (D9).
Existing configurations keep working.

## 2026-12-21: RPM builds moved to the central ozo-rpmbuild.py

The human decided (OZO-RPMBuild DECISIONS.md D3) that one script,
`ozo-rpmbuild.py` in the private OZO-RPMBuild repository, builds every OZO
package. This repo's `ozo-rpmbuild.sh` and its build-script bats tests are
gone; `ozo-rpmbuild.json` (tarball files and rpmlintrc) is all that is left
here, checked by `tests/unit/ozo-rpmbuild-json.bats` (needs python3). The
package test now needs `OZO_RPMBUILD_PY` set to the path of
`ozo-rpmbuild.py`, and fails without it. Build on a host:
`./ozo-rpmbuild.py --clone-dir ~/Git/OZO-MariaDB-Backup` from the OZO-RPMBuild clone,
on a clean `main` level with `origin/main`. **Merge order:** `main` must
carry `ozo-rpmbuild.json` before the central script can build it; no
release is needed for that, so it can ride along with the next one. Verified 2026-12-21: see the unit-test and package-test runs in KNOWLEDGE.md.

**2026-12-22, Debian 13 package (Linny):** `debian/` and `ozo-debbuild.json`
(committed 2026-12-21) now have tests: `tests/unit/ozo-debbuild-json.bats`
(unit suite 87/87 on ozo-lab-alma10) and the opt-in Debian package test
`bash tests/package/deb-package-test.sh` (49/49 in a `debian:13` container, with and without
`OZO_DEBBUILD_PY`). README has a Debian 13 install section (marked "coming":
the APT repository at `https://repositories.onezeroone.dev/deb` isn't live
yet) and the new test commands; CHANGELOG has an Unreleased line. **Packaging fix:** the postinst now also makes `/etc/ozo-mariadb-backup.conf.dpkg-old` and `.dpkg-dist` 0600: installing over a hand-copied 0644 configuration left the set-aside copy (with the password, for `.dpkg-old`) 0644, because dpkg keeps the old file's mode. Details:
KNOWLEDGE.md, "Building the DEB". **Merge order:** `main` needs `debian/`
and `ozo-debbuild.json` before `ozo-debbuild.py` can build a signed package.

- **2026-12-06 cycle (D2, D3, D4):** review with DeBrA and PaulBlart, first
  test suite, every confirmed bug fixed: no password on the command line,
  config and dumps 0600, a failed or partial dump fails the run, `utf8mb4`
  with routines, triggers and events. Reviews: [CODE](REVIEW-2026-12-06-CODE.md),
  [DATABASE](REVIEW-2026-12-06-DATABASE.md),
  [SECURITY](REVIEW-2026-12-06-SECURITY.md),
  [LICENCE](REVIEW-2026-12-06-LICENCE.md), [TESTS](REVIEW-2026-12-06-TESTS.md).
- **2026-12-07, the human's decisions (DeBrA):** log tag
  `ozo-mariadb-backup` (D5); socket authentication is the default for new
  installs, password kept as an option (D6: unset `MARIADB_DUMP_AUTH` means
  password when a user or password is set, otherwise socket, so 1.0.x
  configs need no edits); an open dump directory is made 0700 (D7); a
  `flock` lock (D8). Finding: before MariaDB 11.6 a dedicated
  `unix_socket AS 'root'` account can't log in, so on EL9 and EL10 socket
  mode means database root over the socket.

**Contesta's official run (2026-12-07): Green and sound.** Unit 90/90 on
AlmaLinux 10 and Debian 13 (clean non-root container: 89 + 1 root-only
skip); restore integration 21 + 1 skip on MariaDB 10.11.19 and 11.8.9;
cross-version restore both ways; package lifecycle 19/19 (1.0.2 to the new
build). Mutation checks 16 of 17 killed; DeBrA then added the missing test
(PASS without USER stays password mode), which kills the 17th: unit 91/91
on both VMs. Package lifecycle rerun after the renumbering: 19/19.

## Blocker

None. The RPM build waits on the human (steps 1 and 2).

## Next steps

- **Linny, next cycle (Contesta's gaps, 2026-12-22):** a licence-agreement unit test (spec `License:` equals each script's SPDX line; `debian/copyright` says `GPL-3` and names common-licenses/GPL-3; LICENSE is version 3). Optional: the RPM lifecycle test checks the installed version.
0. **2.0.1 released 2026-12-07** ([v2.0.1](https://github.com/onezeroone-dev/OZO-MariaDB-Backup/releases/tag/v2.0.1), PR #6). Built and published by the human on 2026-12-07; the 2.0.0 RPMs were removed from the public server as superseded. The human builds by pulling `main` and running `./ozo-rpmbuild.sh`.
   **2.0.1 (2026-12-07, D11):** the published 2.0.0 RPM had 0775
   `/usr/share/doc/ozo-mariadb-backup` and `/usr/share/licenses/ozo-mariadb-backup`, caused by the build
   hosts' deliberate default ACL on `/srv/rpmbuild`. Fixed with
   `%defattr(-,root,root,0755)`; `ozo-rpmbuild.sh` now also lints the built
   RPM (filters in `ozo-mariadb-backup.rpmlintrc`, each deliberate); the package test
   applies a default ACL as a regression test. **Contesta 2026-12-07: Green
   and sound**: unit 94/94 on ozo-lab-alma10 and ozo-lab-debian13,
   package test 23/23 on EL10 and EL9 (new runner `tests/package/run-package-test.sh`); the tests fail on 2.0.0 and on 2.0.1 without `%defattr`;
   the built-RPM lint stops the build before signing.
   Follow-ups from Contesta's run:
   - Done 2026-12-21: `tests/package/run-package-test.sh` is in `lint.bats`'s shellcheck list.
   - Optional: build the new RPM in an EL9 container too (`run-package-test.sh:47` builds on EL10 only), and keep an unfiltered rpmlint check with its own allow-list, as ozo-znap-and-zhip and ozo-virt-install do. Linny.
0b. **Superseded 2026-12-22 by the GPL-3.0-only switch in 2.1.0 (see top); EL9 now warns `invalid-license GPL-3.0-only`, a warning only.** Was (the human, 2026-12-07): the RPM build warns
   that `GPL-2.0-only` is not a valid licence. The human thinks both
   hosts warn (to check), so it isn't only EL9's older rpmlint; the
   licence list each rpmlint uses is a **Hypothesis**. Get the exact
   message from each host, then either filter it in `ozo-mariadb-backup.rpmlintrc` for 1.x only or
   use the identifier each release expects; keep the licence itself
   GPL-2.0-only. Linny, with Lawra on the wording.
1. **Decided (D10, 2026-12-07):** DeBrA's two additions stay.
2. **Done 2026-12-07:** the human built the 2.0.0 RPMs on both RPMBuild VMs (pull `main`, `./ozo-rpmbuild.sh`; not from a release tarball) and published them.

## Done but unverified

- EL9 (MariaDB 10.5) and MySQL (`auth_socket`): no lab machine.
- Which EL9 package provides `/usr/bin/flock` (Required by path).
- The central `ozo-rpmbuild.py` with signing on the real build hosts (tested with a throwaway key only).

## Open questions

- Deferred, each visible to operators: drop `--flush-logs` (S2); portable
  `--system=users` accounts file (S6); `--lock-tables` fallback (S5); a
  systemd timer; a restore test for the `mysql` system database (needs a
  scratch server).
