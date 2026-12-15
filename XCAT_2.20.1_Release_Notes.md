# xCAT 2.20.1 Release Notes

xCAT 2.20.1 is the first maintenance release of the 2.20 series. It fixes the openEuler repository
addresses. It does not change the operating system support matrix introduced with
[xCAT 2.20](XCAT_2.20_Release_Notes).

Only the core packages are new. No dependency package changed, so 2.20.1 installs against the
`xcat-dep` repositories published with 2.20.0.

## Highlighted Changes

### openEuler repositories move to repos/openeuler

On openEuler, `go-xcat` and the repository files of `xCAT-release` named `repos/openeuler/...`,
which did not exist, so `go-xcat` could not install xCAT. The openEuler `xcat-core` and `xcat-dep`
repositories are now published under `repos/openeuler/2.20` and `repos/openeuler/latest`. See
[#8109](https://github.com/xcat2/xcat-core/pull/8109), a backport of
[#8091](https://github.com/xcat2/xcat-core/pull/8091).

The openEuler core repositories under `repos/yum/{2.20,latest}/xcat-core/openeuler*` are removed.
A node installed from that path fails `dnf update` until its repository file names the new path:

```sh
sed -i 's#/repos/yum/\(2\.20\|latest\)/xcat-core/openeuler#/repos/openeuler/\1/xcat-core/openeuler#' \
  /etc/yum.repos.d/xcat-core.repo
dnf clean all
dnf update xCAT-release
```

`xCAT-release` 2.20.1 then writes repository files that name `repos/openeuler/latest`.

## Installation

The 2.20.1 repositories are under `repos/yum/2.20`, `repos/openeuler/2.20`, `repos/sles/2.20` and
`repos/apt/2.20`. For EL, openSUSE Leap and Ubuntu, follow the installation steps of
[xCAT 2.20](XCAT_2.20_Release_Notes#installation).

### openEuler

Replace `openeuler24.03sp4` and `x86_64` with the release and architecture of the management node:
`openeuler20.03sp4/x86_64`, `openeuler22.03sp4/x86_64`, `openeuler24.03sp4/x86_64` or
`openeuler24.03/ppc64le`.

```sh
cd /etc/yum.repos.d
curl -fsSO https://xcat.org/files/xcat/repos/openeuler/2.20/xcat-core/openeuler24.03sp4/x86_64/xcat-core.repo
curl -fsSO https://xcat.org/files/xcat/repos/openeuler/2.20/xcat-dep/openeuler24.03sp4/x86_64/xcat-dep.repo
curl -fsSO https://xcat.org/files/xcat/repos/yum/2.20/xcat-dep/common/xcat-dep-common.repo
dnf install -y xCAT
```

## Offline tarball bundles

- EL core: <https://xcat.org/files/xcat/xcat-core/2.20.x_Linux/xcat-core-2.20.1-linux.tar.bz2>
- SLES core: <https://xcat.org/files/xcat/xcat-core/2.20.x_Linux_sles/xcat-core-2.20.1-linux.tar.bz2>
- Ubuntu core: <https://xcat.org/files/xcat/xcat-core/2.20.x_Ubuntu/xcat-core-2.20.1-ubuntu.tar.bz2>

A core bundle holds the xCAT packages only, so an offline install needs the dependency bundle as
well. Its contents are the ones published with 2.20.0:

- EL dep: <https://xcat.org/files/xcat/xcat-dep/2.x_Linux/xcat-dep-2.20.1-linux.tar.bz2>
- openEuler dep: <https://xcat.org/files/xcat/xcat-dep/2.x_Linux_openeuler/xcat-dep-2.20.1-linux.tar.bz2>
- SLES dep: <https://xcat.org/files/xcat/xcat-dep/2.x_Linux_sles/xcat-dep-2.20.1-linux.tar.bz2>
- Ubuntu dep: <https://xcat.org/files/xcat/xcat-dep/2.x_Ubuntu/xcat-dep-2.20.1-ubuntu.tar.bz2>

Each bundle unpacks to a directory with `mklocalrepo.sh`, which points the package manager at the
unpacked tree.

## Source

The signed tag and the GitHub source archives are on the
[xCAT 2.20.1 release page](https://github.com/xcat2/xcat-core/releases/tag/2.20.1).

The complete change set is the
[2.20.0...2.20.1 comparison](https://github.com/xcat2/xcat-core/compare/2.20.0...2.20.1).

## Documentation

Complete documentation is hosted at <https://xcat-docs.readthedocs.io/>.
