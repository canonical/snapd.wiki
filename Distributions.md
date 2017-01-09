This page documents status of snapd across various operating systems and distributions.

# Support Matrix

The following matrix shows which version of snapd is available in each of the listed environments.
Not all environments are listed, see below for details.

| Operating System    | Status      | Version | Notes                   |
| ------------------- |:-----------:| ------- | ----------------------- |
| Ubuntu 14.04 LTS    | In progress | TBD     |                         |
| Ubuntu 16.04 LTS    | Supported   | 2.20.1  |                         |
| Debian (testing)    | Outdated    | 2.20    | _devmode_               |
| Debian (unstable)   | Outdated    | 2.20    | _devmode_               |
| Fedora 25           | In progress | N/A     | _devmode_, _no-classic_ |
| CentOS 7            | Unsupported | N/A     | N/A                     |
| RHEL 7.3            | Unsupported | N/A     | N/A                     |
| Arch                | Outdated    | 2.16    | _devmode_               |
| Gentoo              | Outdated    | 2.15    | _devmode_               |
| OpenSUSE Leap 42.2  | Unsupported | TBD     | N/A                     |
| OpenSUSE Tumbleweed | Unsupported | TBD     | N/A                     |

_devmode_: confinement technology is not fully supported and all snaps are installed in development mode.

_no-classic_: because of distribution policy to remove `/snap` directory, snaps using classic confinement are not supported.

# Linux Distributions (in alphabetical order)

## Arch

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.16 (snapd) 1.0.41 (snap-confine)                               |
| Confinement  | not available                                                    |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.archlinux.org/?string=snapd)                |
|              | [snapd-confine](https://bugs.archlinux.org/?string=snap-confine) |
| Arch Wiki    | [Snapd](https://wiki.archlinux.org/index.php/Snapd)              |

Snapd is maintained by the Arch packaging community. The primary contact is _Timothy Redaelli_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://www.archlinux.org/packages/community/x86_64/snapd/
 - https://www.archlinux.org/packages/community/x86_64/snap-confine/

The released version of `snapd` is `2.16`, this is coupled with `snap-confine` `1.0.41`. Note that this version number denotes a pre-merged `snap-confine`. It is likely that the next packaging update will bring both versions in sync as it is now done in Ubuntu.

Upstream development is not actively tested on Arch. This is tracked as https://github.com/snapcore/snapd/issues/2552

Arch doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Arch will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Arch

Note that Arch is a rolling release distribution, the following table is only a snapshot.

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.8.13   |
| systemd     | 232      |
| libseccomp  | 2.3.1    |
| libapparmor | 2.10     |
| golang      | 1.7.4    |
| gcc         | 6.2.1    |

## CentOS

CentOS is not currently supported. It is likely that once all the issues affecting Fedora are resolved then CentOS can be enabled via the EPL7 repository.

### Essential Dependencies in CentOS

| Component   | CentOS 7 |
| ----------- |:--------:|
| kernel      | 3.10.0   |
| systemd     | 219      |
| libseccomp  | 2.3.1    |
| libselinux  | 2.5      |
| golang      | 1.6.3    |
| gcc         | 4.8.5    |

## Debian

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20 (testing), 2.20 (unstable)                                  |
| Confinement  | none                                                             |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.debian.org/snapd)                           |
|              | [snapd-confine](https://bugs.debian.org/snap-confine)            |

Snapd is maintained by the Debian packaging community. The primary contact is _Steve Langasek_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://packages.debian.org/sid/snapd
 - https://packages.debian.org/sid/snap-confine

Upstream development is not actively tested on Debian. This is tracked as https://github.com/snapcore/snapd/issues/2553

Debian doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Debian will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Debian

| Component   | (Testing) | (Unstable) |
| ----------- |:---------:|:-----------|
| kernel      | 3.10.0    | 4.8        |
| systemd     | 219       | 232        |
| libseccomp  | 2.3.1     | 3.3.1      |
| libselinux  | 2.5       | 2.10.95    |
| golang      | 1.6.3     | 1.7        |
| gcc         | 4.8.5     | 6.2.1      |

## Elementary

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Loki)                                                    |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | indirectly, via ubuntu                                           |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Since Elementary is a derivative of Ubuntu using the same binary packages pretty much everything that applies to Ubuntu is true for Elementary. Since the Loki release of elementary, snapd supports confinement based on apparmor.

### Essential Dependencies in Elementary

| Component   | (Loki)  |
| ----------- |:-------:|
| kernel      | 4.4.0   |
| systemd     | 229     |
| libseccomp  | 2.2.3   |
| libapparmor | 2.10.95 |
| libselinux  | 2.4     |
| golang      | 1.6.2   |
| gcc         | 5.4.0   |

## Fedora

Fedora is not currently supported but there's been a great deal of work towards making snapd work correctly there. The two packages `snapd` and `snap-confine` are now accepted into Fedora. There are two issues that block general release into Fedora 24 and 25 (Fedora 23 is affected by another issue but it is not essential as that release is no longer supported).

Bugs blocking Fedora release:
 - https://github.com/snapcore/snapd/issues/2568
 - https://github.com/snapcore/snapd/issues/2569

In the past Fedora work was progressing in a COPR repository but since it was approved into the distribution the work has moved entirely into the official git repositories instead. Snapd and snap-confine can be built and managed with `fedpkg`, just like any package in Fedora.

Packages are maintained in the Fedora git repository. The primary contact is _Zygmunt Krynicki_.
 - https://admin.fedoraproject.org/pkgdb/package/rpms/snapd/
 - https://admin.fedoraproject.org/pkgdb/package/rpms/snap-confine/

### Essential Dependencies in Fedora

| Component   | 23       | 24       | 25       |
| ----------- |:--------:|:--------:|:--------:|
| kernel      | 4.8.13   | 4.8.15   | 4.8.15   |
| systemd     | 222      | 229      | 231      |
| libseccomp  | 2.3.1    | 2.3.1    | 2.3.1    |
| libselinux  | 2.4      | 2.5      | 2.5      |
| golang      | 1.5.4    | 1.6.4    | 1.7.4    |
| gcc         | 5.3.1    | 6.3.1    | 6.3.1    |

## Gentoo

| Essential    | Data                                                      |
| -----------: | --------------------------------------------------------- |
| Version      | 2.15.2                                                    |
| Confinement  | none                                                      |
| Automatic CI | none                                                      |
| Bug reports  | [On GitHub](https://github.com/zyga/gentoo-snappy/issues) |

Gentoo is currently supported with an outdated portage overlay.

https://github.com/zyga/gentoo-snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this overlay or merge it into the official portage tree then please open an issue or get back to us in any way.

## OpenSUSE

OpenSUSE support is not finished. While it is possible to run snapd on OpenSUSE Leap 42.1, significant packaging work remains to get to a point where it works. Packaging is maintained in the Open Build Service at

https://build.opensuse.org/project/show/system:snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this repository or merge it into the official repository then please open an issue or get back to us in any way.

Bugs blocking Fedora release:
 - https://github.com/snapcore/snapd/issues/2576

In addition, we need to investigate the rules with regards to bundling dependencies in golang projects. If allowed then snapd can build as-is. If not allowed the snapd must be de-vendorized and all the relevant libraries need to be maintained.

### Essential Dependencies in OpenSUSE

| Component   | Leap 42.1 | Leap 42.2 | Tumbleweed |
| ----------- |:---------:|:---------:|:----------:|
| kernel      | 4.1.36    |           |            |
| systemd     | 210       |           |            |
| libseccomp  | 2.1.1     |           |            |
| libapparmor | 2.10.1    |           |            |
| golang      | 1.5.4     |           |            |
| gcc         | 4.8       |           |            |

## RHEL

RHEL is currently not supported. It is possible to build snapd and run it there but that work is going to be, most likely, derived from CentOS packages. A manual experiment was done to build `snapd` natively on RHEL 7 with upstream binary golang compiler.

### Essential Dependencies in RHEL

| Component   | RHEL 7.3  |
| ----------- |:---------:|
| kernel      | 3.10.0    |
| systemd     | 219       |
| libseccomp  | 2.3.1     |
| libselinux  | 2.5       |
| golang      | none      |
| gcc         | 4.8.5     |

## Ubuntu

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Xenial), 2.20.1 (Yakkety), 2.20.1 (Zesty)                |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | with autopkgtest and spread                                      |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian. From this repository Xenial releases are made. Releases for Yakkety and Zesty are derived from the Xenial release. Ongoing work on Trusty is made with separate packaging.

### Snapd on Ubuntu 14.04 (Trusty)

As of 3rd of January 2This page documents status of snapd across various operating systems and distributions.

# Support Matrix

The following matrix shows which version of snapd is available in each of the listed environments.
Not all environments are listed, see below for details.

| Operating System    | Status      | Version | Notes                   |
| ------------------- |:-----------:| ------- | ----------------------- |
| Ubuntu 14.04 LTS    | In progress | TBD     |                         |
| Ubuntu 16.04 LTS    | Supported   | 2.20.1  |                         |
| Debian (testing)    | Outdated    | 2.20    | _devmode_               |
| Debian (unstable)   | Outdated    | 2.20    | _devmode_               |
| Fedora 25           | In progress | N/A     | _devmode_, _no-classic_ |
| CentOS 7            | Unsupported | N/A     | N/A                     |
| RHEL 7.3            | Unsupported | N/A     | N/A                     |
| Arch                | Outdated    | 2.16    | _devmode_               |
| Gentoo              | Outdated    | 2.15    | _devmode_               |
| OpenSUSE Leap 42.2  | Unsupported | TBD     | N/A                     |
| OpenSUSE Tumbleweed | Unsupported | TBD     | N/A                     |

_devmode_: confinement technology is not fully supported and all snaps are installed in development mode.

_no-classic_: because of distribution policy to remove `/snap` directory, snaps using classic confinement are not supported.

# Linux Distributions (in alphabetical order)

## Arch

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.16 (snapd) 1.0.41 (snap-confine)                               |
| Confinement  | not available                                                    |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.archlinux.org/?string=snapd)                |
|              | [snapd-confine](https://bugs.archlinux.org/?string=snap-confine) |
| Arch Wiki    | [Snapd](https://wiki.archlinux.org/index.php/Snapd)              |

Snapd is maintained by the Arch packaging community. The primary contact is _Timothy Redaelli_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://www.archlinux.org/packages/community/x86_64/snapd/
 - https://www.archlinux.org/packages/community/x86_64/snap-confine/

The released version of `snapd` is `2.16`, this is coupled with `snap-confine` `1.0.41`. Note that this version number denotes a pre-merged `snap-confine`. It is likely that the next packaging update will bring both versions in sync as it is now done in Ubuntu.

Upstream development is not actively tested on Arch. This is tracked as https://github.com/snapcore/snapd/issues/2552

Arch doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Arch will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Arch

Note that Arch is a rolling release distribution, the following table is only a snapshot.

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.8.13   |
| systemd     | 232      |
| libseccomp  | 2.3.1    |
| libapparmor | 2.10     |
| golang      | 1.7.4    |
| gcc         | 6.2.1    |

## CentOS

CentOS is not currently supported. It is likely that once all the issues affecting Fedora are resolved then CentOS can be enabled via the EPL7 repository.

### Essential Dependencies in CentOS

| Component   | CentOS 7 |
| ----------- |:--------:|
| kernel      | 3.10.0   |
| systemd     | 219      |
| libseccomp  | 2.3.1    |
| libselinux  | 2.5      |
| golang      | 1.6.3    |
| gcc         | 4.8.5    |

## Debian

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20 (testing), 2.20 (unstable)                                  |
| Confinement  | none                                                             |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.debian.org/snapd)                           |
|              | [snapd-confine](https://bugs.debian.org/snap-confine)            |

Snapd is maintained by the Debian packaging community. The primary contact is _Steve Langasek_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://packages.debian.org/sid/snapd
 - https://packages.debian.org/sid/snap-confine

Upstream development is not actively tested on Debian. This is tracked as https://github.com/snapcore/snapd/issues/2553

Debian doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Debian will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Debian

| Component   | (Testing) | (Unstable) |
| ----------- |:---------:|:-----------|
| kernel      | 3.10.0    | 4.8        |
| systemd     | 219       | 232        |
| libseccomp  | 2.3.1     | 3.3.1      |
| libselinux  | 2.5       | 2.10.95    |
| golang      | 1.6.3     | 1.7        |
| gcc         | 4.8.5     | 6.2.1      |

## Elementary

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Loki)                                                    |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | indirectly, via ubuntu                                           |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Since Elementary is a derivative of Ubuntu using the same binary packages pretty much everything that applies to Ubuntu is true for Elementary. Since the Loki release of elementary, snapd supports confinement based on apparmor.

### Essential Dependencies in Elementary

| Component   | (Loki)  |
| ----------- |:-------:|
| kernel      | 4.4.0   |
| systemd     | 229     |
| libseccomp  | 2.2.3   |
| libapparmor | 2.10.95 |
| libselinux  | 2.4     |
| golang      | 1.6.2   |
| gcc         | 5.4.0   |

## Fedora

Fedora is not currently supported but there's been a great deal of work towards making snapd work correctly there. The two packages `snapd` and `snap-confine` are now accepted into Fedora. There are two issues that block general release into Fedora 24 and 25 (Fedora 23 is affected by another issue but it is not essential as that release is no longer supported).

Bugs blocking Fedora release:
 - https://github.com/snapcore/snapd/issues/2568
 - https://github.com/snapcore/snapd/issues/2569

In the past Fedora work was progressing in a COPR repository but since it was approved into the distribution the work has moved entirely into the official git repositories instead. Snapd and snap-confine can be built and managed with `fedpkg`, just like any package in Fedora.

### Essential Dependencies in Fedora

| Component   | 23       | 24       | 25       |
| ----------- |:--------:|:--------:|:--------:|
| kernel      | 4.8.13   | 4.8.15   | 4.8.15   |
| systemd     | 222      | 229      | 231      |
| libseccomp  | 2.3.1    | 2.3.1    | 2.3.1    |
| libselinux  | 2.4      | 2.5      | 2.5      |
| golang      | 1.5.4    | 1.6.4    | 1.7.4    |
| gcc         | 5.3.1    | 6.3.1    | 6.3.1    |

## Gentoo

| Essential    | Data                                                      |
| -----------: | --------------------------------------------------------- |
| Version      | 2.15.2                                                    |
| Confinement  | none                                                      |
| Automatic CI | none                                                      |
| Bug reports  | [On GitHub](https://github.com/zyga/gentoo-snappy/issues) |

Gentoo is currently supported with an outdated portage overlay.

https://github.com/zyga/gentoo-snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this overlay or merge it into the official portage tree then please open an issue or get back to us in any way.

## OpenSUSE

OpenSUSE support is not finished. While it is possible to run snapd on OpenSUSE Leap 42.1, significant packaging work remains to get to a point where it works. Packaging is maintained in the Open Build Service at

https://build.opensuse.org/project/show/system:snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this repository or merge it into the official repository then please open an issue or get back to us in any way.
This page documents status of snapd across various operating systems and distributions.

# Support Matrix

The following matrix shows which version of snapd is available in each of the listed environments.
Not all environments are listed, see below for details.

| Operating System    | Status      | Version | Notes                   |
| ------------------- |:-----------:| ------- | ----------------------- |
| Ubuntu 14.04 LTS    | In progress | TBD     |                         |
| Ubuntu 16.04 LTS    | Supported   | 2.20.1  |                         |
| Debian (testing)    | Outdated    | 2.20    | _devmode_               |
| Debian (unstable)   | Outdated    | 2.20    | _devmode_               |
| Fedora 25           | In progress | N/A     | _devmode_, _no-classic_ |
| CentOS 7            | Unsupported | N/A     | N/A                     |
| RHEL 7.3            | Unsupported | N/A     | N/A                     |
| Arch                | Outdated    | 2.16    | _devmode_               |
| Gentoo              | Outdated    | 2.15    | _devmode_               |
| OpenSUSE Leap 42.2  | Unsupported | TBD     | N/A                     |
| OpenSUSE Tumbleweed | Unsupported | TBD     | N/A                     |

_devmode_: confinement technology is not fully supported and all snaps are installed in development mode.

_no-classic_: because of distribution policy to remove `/snap` directory, snaps using classic confinement are not supported.

# Linux Distributions (in alphabetical order)

## Arch

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.16 (snapd) 1.0.41 (snap-confine)                               |
| Confinement  | not available                                                    |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.archlinux.org/?string=snapd)                |
|              | [snapd-confine](https://bugs.archlinux.org/?string=snap-confine) |
| Arch Wiki    | [Snapd](https://wiki.archlinux.org/index.php/Snapd)              |

Snapd is maintained by the Arch packaging community. The primary contact is _Timothy Redaelli_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://www.archlinux.org/packages/community/x86_64/snapd/
 - https://www.archlinux.org/packages/community/x86_64/snap-confine/

The released version of `snapd` is `2.16`, this is coupled with `snap-confine` `1.0.41`. Note that this version number denotes a pre-merged `snap-confine`. It is likely that the next packaging update will bring both versions in sync as it is now done in Ubuntu.

Upstream development is not actively tested on Arch. This is tracked as https://github.com/snapcore/snapd/issues/2552

Arch doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Arch will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Arch

Note that Arch is a rolling release distribution, the following table is only a snapshot.

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.8.13   |
| systemd     | 232      |
| libseccomp  | 2.3.1    |
| libapparmor | 2.10     |
| golang      | 1.7.4    |
| gcc         | 6.2.1    |

## CentOS

CentOS is not currently supported. It is likely that once all the issues affecting Fedora are resolved then CentOS can be enabled via the EPL7 repository.

### Essential Dependencies in CentOS

| Component   | CentOS 7 |
| ----------- |:--------:|
| kernel      | 3.10.0   |
| systemd     | 219      |
| libseccomp  | 2.3.1    |
| libselinux  | 2.5      |
| golang      | 1.6.3    |
| gcc         | 4.8.5    |

## Debian

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20 (testing), 2.20 (unstable)                                  |
| Confinement  | none                                                             |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.debian.org/snapd)                           |
|              | [snapd-confine](https://bugs.debian.org/snap-confine)            |

Snapd is maintained by the Debian packaging community. The primary contact is _Steve Langasek_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://packages.debian.org/sid/snapd
 - https://packages.debian.org/sid/snap-confine

Upstream development is not actively tested on Debian. This is tracked as https://github.com/snapcore/snapd/issues/2553

Debian doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Debian will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies in Debian

| Component   | (Testing) | (Unstable) |
| ----------- |:---------:|:-----------|
| kernel      | 3.10.0    | 4.8        |
| systemd     | 219       | 232        |
| libseccomp  | 2.3.1     | 3.3.1      |
| libselinux  | 2.5       | 2.10.95    |
| golang      | 1.6.3     | 1.7        |
| gcc         | 4.8.5     | 6.2.1      |

## Elementary

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Loki)                                                    |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | indirectly, via ubuntu                                           |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Since Elementary is a derivative of Ubuntu using the same binary packages pretty much everything that applies to Ubuntu is true for Elementary. Since the Loki release of elementary, snapd supports confinement based on apparmor.

### Essential Dependencies in Elementary

| Component   | (Loki)  |
| ----------- |:-------:|
| kernel      | 4.4.0   |
| systemd     | 229     |
| libseccomp  | 2.2.3   |
| libapparmor | 2.10.95 |
| libselinux  | 2.4     |
| golang      | 1.6.2   |
| gcc         | 5.4.0   |

## Fedora

Fedora is not currently supported but there's been a great deal of work towards making snapd work correctly there. The two packages `snapd` and `snap-confine` are now accepted into Fedora. There are two issues that block general release into Fedora 24 and 25 (Fedora 23 is affected by another issue but it is not essential as that release is no longer supported).

Bugs blocking Fedora release:
 - https://github.com/snapcore/snapd/issues/2568
 - https://github.com/snapcore/snapd/issues/2569

In the past Fedora work was progressing in a COPR repository but since it was approved into the distribution the work has moved entirely into the official git repositories instead. Snapd and snap-confine can be built and managed with `fedpkg`, just like any package in Fedora.

### Essential Dependencies in Fedora

| Component   | 23       | 24       | 25       |
| ----------- |:--------:|:--------:|:--------:|
| kernel      | 4.8.13   | 4.8.15   | 4.8.15   |
| systemd     | 222      | 229      | 231      |
| libseccomp  | 2.3.1    | 2.3.1    | 2.3.1    |
| libselinux  | 2.4      | 2.5      | 2.5      |
| golang      | 1.5.4    | 1.6.4    | 1.7.4    |
| gcc         | 5.3.1    | 6.3.1    | 6.3.1    |

## Gentoo

| Essential    | Data                                                      |
| -----------: | --------------------------------------------------------- |
| Version      | 2.15.2                                                    |
| Confinement  | none                                                      |
| Automatic CI | none                                                      |
| Bug reports  | [On GitHub](https://github.com/zyga/gentoo-snappy/issues) |

Gentoo is currently supported with an outdated portage overlay.

https://github.com/zyga/gentoo-snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this overlay or merge it into the official portage tree then please open an issue or get back to us in any way.

## OpenSUSE

OpenSUSE support is not finished. While it is possible to run snapd on OpenSUSE Leap 42.1, significant packaging work remains to get to a point where it works, primarily to bring all the required golang packages into the distribution. Packaging is maintained in the Open Build Service at

https://build.opensuse.org/project/show/system:snappy

Contributions to update to the latest releases are welcome. If you'd like to maintain this repository or merge it into the official repository then please open an issue or get back to us in any way.

### Essential Dependencies in OpenSUSE

| Component   | Leap 42.1 | Leap 42.2 | Tumbleweed |
| ----------- |:---------:|:---------:|:----------:|
| kernel      | 4.1.36    |           |            |
| systemd     | 210       |           |            |
| libseccomp  | 2.1.1     |           |            |
| libapparmor | 2.10.1    |           |            |
| golang      | 1.5.4     |           |            |
| gcc         | 4.8       |           |            |

## RHEL

RHEL is currently not supported. It is possible to build snapd and run it there but that work is going to be, most likely, derived from CentOS packages. A manual experiment was done to build `snapd` natively on RHEL 7 with upstream binary golang compiler.

### Essential Dependencies in RHEL

| Component   | RHEL 7.3  |
| ----------- |:---------:|
| kernel      | 3.10.0    |
| systemd     | 219       |
| libseccomp  | 2.3.1     |
| libselinux  | 2.5       |
| golang      | none      |
| gcc         | 4.8.5     |

## Ubuntu

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Xenial), 2.20.1 (Yakkety), 2.20.1 (Zesty)                |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | with autopkgtest and spread                                      |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian. From this repository Xenial releases are made. Releases for Yakkety and Zesty are derived from the Xenial release. Ongoing work on Trusty is made with separate packaging.

### Snapd on Ubuntu 14.04 (Trusty)

As of 3rd of January 2017 the `libseccomp` library needs to be updated to unblock the release. This is tracked in bug  [LP: #1653487](https://bugs.launchpad.net/ubuntu/+source/snap-confine/+bug/1653487)

### Essential Dependencies in Ubuntu

| Component   | (Trusty) | (Xenial) | (Yakkety) |
| ----------- |:--------:|:--------:|:---------:|
| kernel      | 4.4.0    | 4.4.0    | 4.8.0     |
| systemd     | 204      | 229      | 231       |
| libseccomp  | 2.1.0    | 2.2.3    | 2.3.1     |
| libapparmor | 2.8.95   | 2.10.95  | 2.10.95   |
| golang      | N/A      | 1.6      | 1.6.1     |
| gcc         | 4.8.2    | 5.3.1    | 6.1.1     |

Note that Trusty uses the Xenial kernel via the LTS enablement packages.
Ubuntu 14.10, 15.04 and 15.10 have reached End-Of-Life status and will not receive further support.

Note that the 14.04 build of snapd uses `golang-1.6`.

## OpenWRT

TBD

# Other Operating Systems

## Windows 10 with Linux subsystem

Snappy is not supported in the Windows 10 Linux subsystem at this time.

## MacOS

Snappy is not supported on any version of MacOS at this time.
TODO file bugs on stuff that blocks suse support.

### Essential Dependencies in OpenSUSE

| Component   | Leap 42.1 | Leap 42.2 | Tumbleweed |
| ----------- |:---------:|:---------:|:----------:|
| kernel      | 4.1.36    |           |            |
| systemd     | 210       |           |            |
| libseccomp  | 2.1.1     |           |            |
| libapparmor | 2.10.1    |           |            |
| golang      | 1.5.4     |           |            |
| gcc         | 4.8       |           |            |

## RHEL

RHEL is currently not supported. It is possible to build snapd and run it there but that work is going to be, most likely, derived from CentOS packages. A manual experiment was done to build `snapd` natively on RHEL 7 with upstream binary golang compiler.

### Essential Dependencies in RHEL

| Component   | RHEL 7.3  |
| ----------- |:---------:|
| kernel      | 3.10.0    |
| systemd     | 219       |
| libseccomp  | 2.3.1     |
| libselinux  | 2.5       |
| golang      | none      |
| gcc         | 4.8.5     |

## Ubuntu

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.20.1 (Xenial), 2.20.1 (Yakkety), 2.20.1 (Zesty)                |
| Confinement  | apparmor, seccomp                                                |
| Automatic CI | with autopkgtest and spread                                      |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian. From this repository Xenial releases are made. Releases for Yakkety and Zesty are derived from the Xenial release. Ongoing work on Trusty is made with separate packaging.

### Snapd on Ubuntu 14.04 (Trusty)

As of 3rd of January 2017 the `libseccomp` library needs to be updated to unblock the release. This is tracked in bug  [LP: #1653487](https://bugs.launchpad.net/ubuntu/+source/snap-confine/+bug/1653487)

### Essential Dependencies in Ubuntu

| Component   | (Trusty) | (Xenial) | (Yakkety) |
| ----------- |:--------:|:--------:|:---------:|
| kernel      | 4.4.0    | 4.4.0    | 4.8.0     |
| systemd     | 204      | 229      | 231       |
| libseccomp  | 2.1.0    | 2.2.3    | 2.3.1     |
| libapparmor | 2.8.95   | 2.10.95  | 2.10.95   |
| golang      | N/A      | 1.6      | 1.6.1     |
| gcc         | 4.8.2    | 5.3.1    | 6.1.1     |

Note that Trusty uses the Xenial kernel via the LTS enablement packages.
Ubuntu 14.10, 15.04 and 15.10 have reached End-Of-Life status and will not receive further support.

Note that the 14.04 build of snapd uses `golang-1.6`.

## OpenWRT

TBD

# Other Operating Systems

## Windows 10 with Linux subsystem

Snappy is not supported in the Windows 10 Linux subsystem at this time.

## MacOS

Snappy is not supported on any version of MacOS at this time.017 the `libseccomp` library needs to be updated to unblock the release. This is tracked in bug  [LP: #1653487](https://bugs.launchpad.net/ubuntu/+source/snap-confine/+bug/1653487)

### Essential Dependencies in Ubuntu

| Component   | (Trusty) | (Xenial) | (Yakkety) |
| ----------- |:--------:|:--------:|:---------:|
| kernel      | 4.4.0    | 4.4.0    | 4.8.0     |
| systemd     | 204      | 229      | 231       |
| libseccomp  | 2.1.0    | 2.2.3    | 2.3.1     |
| libapparmor | 2.8.95   | 2.10.95  | 2.10.95   |
| golang      | N/A      | 1.6      | 1.6.1     |
| gcc         | 4.8.2    | 5.3.1    | 6.1.1     |

Note that Trusty uses the Xenial kernel via the LTS enablement packages.
Ubuntu 14.10, 15.04 and 15.10 have reached End-Of-Life status and will not receive further support.

Note that the 14.04 build of snapd uses `golang-1.6`.

## OpenWRT

TBD

# Other Operating Systems

## Windows 10 with Linux subsystem

Snappy is not supported in the Windows 10 Linux subsystem at this time.

## MacOS

Snappy is not supported on any version of MacOS at this time.