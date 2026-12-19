# TODO

Open work for refreshing repo.gw.fi. The process each item follows is
in [README.md](README.md).

## Migrate each package to git and rebuild

Packages in `gw-stable` as of the listing taken on 2026-12-19. For
each: move the source into a git repository, rebuild it with sbuild
for every supported codename and both architectures, and publish.

- [ ] `colorless` — `109`, arch `all`; in bullseye, bookworm, trixie.
- [ ] `cronrun` — `2.2-2`, arch `all`; in bullseye, bookworm, trixie.
- [ ] `gw-archive-keyring` — `2022.1.1`, arch `all`; in bullseye,
  bookworm, trixie.
- [ ] `netname` — arch `amd64` and `arm64`; `2.2-1` in bullseye and
  bookworm, `2.2-1~gw+debian13` in trixie. The trixie version sorts
  below the bookworm one, so a host upgraded from bookworm keeps the
  bookworm build; the rebuild should fix the ordering across releases.
- [ ] `osname` — `2.0-1`, arch `all`; in bullseye, bookworm, trixie.

Also in the testing repository (`gw-testing`, trixie, amd64 only):

- [ ] `dhcpsd` — `0.0.6`, with its `-dbgsym` package.

## New packages

- [ ] `debrepo` — packaged as `1.20-1~gw+debian13` and built for trixie
  (`Architecture: all`). Still to do: publishing, then installing it
  on the publishing host in place of the script in `~/bin/share`.
- [ ] `git` — `1:2.56.1-0+~gw+debian13` is built for trixie on amd64
  and arm64 from the `gw-trixie` branch of `suominen/debian-git`.
  Still to do: publishing.

## Process

- [ ] Decide which codenames are still built. `debrepo` lists forky,
  trixie, bookworm and bullseye; the repository has no forky pool yet.
- [ ] Decide whether the arch `all` packages get the
  `~gw+debian<N>` suffix and a rebuild per release, or stay one build
  copied into every pool as they are now.
- [ ] Decide whether new builds go to the testing repository first.

## Improvements from the process review (2026-12-19)

- [ ] Stop publishing different files under one name and version. The
  `colorless_109_all.deb` and `gw-archive-keyring_2022.1.1_all.deb`
  in the trixie pool differ in size from those in the other pools.
- [ ] Make `debrepo dist` safe against clients fetching mid-sync:
  sync the pool before `dists`, and consider `Acquire-By-Hash`.
- [ ] Decide on `Valid-Until` in `Release`. Without it a replayed old
  index is accepted for ever; with it the repository must be re-signed
  on a schedule.
- [ ] Have `debrepo generate-key` print the command the operator
  must run next to protect the new key with a passphrase
  (`debrepo -r <repo> edit-key`, then `passwd`). `generate_key`
  creates the key with `%no-protection` as a workaround, so the
  passphrase has to be added by hand afterwards.
- [ ] Check whether current `gpg` still needs that workaround, or
  whether `generate_key` can create the key with a passphrase
  directly. What the original problem was is not recorded.
- [ ] Keep the `.buildinfo` and build log of each published build.
- [ ] Give `debrepo` a command for the upload step: copy the `.deb`
  files and the source package of a build into the pool of a
  codename, so that the `rsync` in the publishing steps is not typed
  by hand.
