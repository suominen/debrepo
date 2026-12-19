# Building and publishing packages for repo.gw.fi

How Debian packages get from source to the apt repositories at
repo.gw.fi. The same steps apply to every package, so that the whole
repository can be refreshed for a new Debian release.

## Repository layout

Each apt repository is a directory tree on the publishing host,
`beowulf.gw.fi`, signed and synced to the web servers with `debrepo`.
There are two:

- `gw-stable`, in `~/work/repos/gw-stable`, served as
  `https://repo.gw.fi/stable/debian`;
- `gw-testing`, in `~/work/repos/gw-testing`, served as
  `https://repo.gw.fi/testing/debian`.

The repository name is also the name `debrepo` takes with `-r`. Both
trees have the same layout:

    gw-stable/debian/
        dists/<codename>/
            InRelease  Release  Release.gpg
            main/binary-amd64/  Packages  Packages.xz
            main/binary-arm64/  Packages  Packages.xz
            main/source/        Sources  Sources.xz
        pool/<codename>/main/
            <package>_<version>_<arch>.deb
            <name>_<version>.dsc and the tarballs it names

- The pool is per codename and flat. A package that suits several
  releases is copied into each codename's pool.
- There is one component, `main`, and two architectures, `amd64` and
  `arm64`.
- `debrepo` indexes binary packages with `dpkg-scanpackages`. A
  codename whose pool holds `.dsc` files also gets a `Sources` index,
  from `dpkg-scansources`, for use with a `deb-src` line; without any
  it has no `main/source` directory.
- `debrepo` knows the codenames it handles (`list_codenames`). A new
  Debian release has to be added there before its pool is indexed.

## Sources

Every package has a git repository. For software that Debian also
packages, the repository is a clone of Debian's packaging with two
remotes and one branch per target release:

- `upstream` is Debian's packaging repository, `origin` is ours.
- `gw-<codename>` (for example `gw-trixie`) carries our changes on
  top of Debian's packaging branch. The packaging change is a single
  commit, so its patch can be fetched from the forge on its own.

The checkout layout is the usual one: a container directory with one
worktree per branch.

## Version numbers

A package in our repository must never shadow Debian's own build of
the same software, and an upgrade to the next Debian release must move
to that release's package. Our builds carry `~gw+debian<N>`, where
`<N>` is the Debian release number, so that a rebuild for a newer
release sorts above the one for the older release.

- Software Debian does not package: `<upstream>-<rev>~gw+debian<N>`,
  for example `2.2-1~gw+debian13`.
- A newer upstream of software Debian packages:
  `<upstream>-0+~gw+debian<N>`, for example
  `1:2.56.1-0+~gw+debian13`. This sorts below every Debian build of
  that upstream (`-1`, `-1~bpo13+1`, `-0+deb13u1`) and above the bare
  upstream version.
- Do not use `-0~gw`. It sorts below the bare upstream version, and
  packages whose binaries depend on each other with
  `(>> ${source:Upstream-Version})`, as git's do, are then
  uninstallable.
- Keep the epoch Debian uses.

Check the ordering before building, against every Debian version the
package could meet:

    dpkg --compare-versions '1:2.56.1-0+~gw+debian13' lt '1:2.56.1-1' && echo ok
    dpkg --compare-versions '1:2.56.1-0+~gw+debian13' gt '1:2.56.1' && echo ok

`rmadison <package>` lists the versions Debian currently carries.

## Build host setup

Builds run in a throw-away chroot created by `sbuild` in unshare
mode, which needs no root once installed and no chroot maintenance.
Each architecture is built natively, on a host of that architecture
running Debian; every build host needs:

    sudo apt install sbuild mmdebstrap uidmap

The host where sources are prepared also needs `devscripts`, for
`dch` and `uscan`.

The host that uploads the results needs `debrepo` and, for each
repository, a `~/.config/debrepo/config-<repo>` that says where the
repository is on the publishing host:

    UPLOAD_REPO='beowulf.gw.fi:work/repos/gw-testing'

## Building

1. Update the source. For a new upstream release of Debian-packaged
   software, merge the upstream tag into the `gw-<codename>` branch
   and follow the packaging's own conventions for a new release (see
   its `debian/README.source`).

2. Add the changelog entry with the version worked out above and the
   target codename as the distribution:

       dch -b -v '<version>' -D <codename> --force-distribution '<what changed>'

3. When rebuilding Debian's packaging, set `Maintainer` in
   `debian/control` to ourselves and keep the Debian maintainer as
   `XSBC-Original-Maintainer`, so that problems with our build are not
   reported to Debian. Point `Vcs-Git` (with `-b gw-<codename>`) and
   `Vcs-Browser` at our repository.

4. Commit. Amend that commit for later corrections, so the branch
   keeps a single packaging commit.

5. Fetch the upstream tarball into the container directory, named as
   `dpkg-source` expects, and check it against the upstream's published
   checksum:

       uscan --download-version <upstream> --no-symlink
       mv <name>-<upstream>.tar.xz ../<name>_<upstream>.orig.tar.xz

   Native packages have no upstream tarball and skip this step.

6. Build the source package from the worktree:

       dpkg-source -i -I -b .

7. Build the binary packages in a clean chroot of the target release.
   `-A` includes the architecture-independent packages; the package's
   test suite runs as part of the build.

       cd ..
       sbuild --chroot-mode=unshare -d <codename> -A --run-lintian \
           <name>_<version>.dsc

   The `.deb`, `.buildinfo` and `.changes` files land in the current
   directory. The `<version>` in file names has no epoch.

8. Build the other architecture on a host of that architecture, from
   the same source package. Copy the `.dsc` and the tarballs it names
   into a scratch directory there, build without `-A` (the
   architecture-independent packages already exist), and copy the
   results back next to the others:

       d=$(ssh <host> mktemp -d -p /var/tmp)
       rsync -a <name>_<version>.dsc <name>_<version>.debian.tar.xz \
           <name>_<upstream>.orig.tar.xz <host>:$d/
       ssh <host> "cd $d && TMPDIR=/var/tmp sbuild --chroot-mode=unshare \
           -d <codename> --no-arch-all --run-lintian <name>_<version>.dsc"
       rsync -a "<host>:$d/*_<arch>.*" .
       ssh <host> rm -rf $d

   `TMPDIR=/var/tmp` keeps the chroot and the build tree off `/tmp`,
   which is a small tmpfs on some hosts. Check the copies against the
   checksums in the `.changes` file.

## Checking the result

- The sbuild summary says `Status: successful`, and the test suite
  reports no failures.
- Lintian reports no errors. Debian's lintian warns `unknown-field
  Original-Maintainer` for each binary package of a rebuild; that is
  expected.
- A simulated install on a host running the target release resolves:

      apt-get -s install ./<package>_<version>_<arch>.deb ...

  Give it every binary package that must be installed together. This
  catches version numbers that break dependencies between the
  packages.

## Publishing

Publishing makes the packages available to every host that uses the
repository, so it is done by hand, with review. The signing key and
the `debrepo` configuration (`~/.config/debrepo/config-<repo>`) are
on beowulf, so the last three steps run there. The examples publish
to `gw-testing`; for `gw-stable` change the name in each command.

1. On the build host, in the directory with the build results, copy
   the `.deb` files and the source package into the pool on beowulf:

       debrepo -r gw-testing upload <codename> \
           $(ls ./*.deb | grep -v -- '-dbgsym_') ./*.dsc

   A `.dsc` brings every file it names, so the tarballs are not
   listed. Give plain `./*.deb` when the `-dbgsym` packages are
   wanted. `upload` takes only `.deb` and `.dsc` files, and copies
   nothing when one of them, or a file a `.dsc` names, is missing.
   It makes the pool of a codename that has none yet.

2. On beowulf, rebuild and sign the indexes:

       debrepo -r gw-testing release

   `debrepo` has to be version 1.19 or later for the source index.
   It stops, changing nothing for that codename, when a `.dsc` is
   unusable or a file it names is not in the pool.

3. Check the result before it goes out: `Release` changed only for
   the codenames that got new files, and the new packages are listed.

       cd ~/work/repos/gw-testing/debian/dists/<codename>
       grep -A1 '^Package: <name>$' main/binary-*/Packages main/source/Sources
       gpg --verify InRelease

4. Sync to the web servers:

       debrepo -r gw-testing dist
