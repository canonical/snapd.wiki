This page documents status of snapd across various operating systems and distributions.

# Support Matrix

The following matrix shows which version of snapd is available in each of the listed environments.
Not all environments are listed, see below for details.

| Operating System    | Status      | Version | Notes                   |
| ------------------- |:-----------:| ------- | ----------------------- |
| Ubuntu 14.04 LTS    | In progress | TBD     |                         |
| Ubuntu 16.04 LTS    | Supported   | 2.17    |                         |
| Debian (testing)    | Outdated    | 2.16    | _devmode_               |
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

### Essential Dependencies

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

### CentOS 7

### Essential Dependencies

| Component   | Version  |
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
| Version      | 2.20 (unstable) 2.16 (testing)                                   |
| Confinement  | not available                                                    |
| Automatic CI | no                                                               |
| Bug reports  | [snapd](https://bugs.debian.org/snapd)                           |
|              | [snapd-confine](https://bugs.debian.org/snap-confine)            |

Snapd is maintained by the Debian packaging community. The primary contact is _Steve Langasek_. Snapd is available as two packages: `snapd` and `snap-confine`.
 - https://packages.debian.org/sid/snapd
 - https://packages.debian.org/sid/snap-confine

The released version of `snapd` is `2.16` in the testing distribution and `2.20` in the unstable distribution. This is coupled with `snap-confine` `1.0.41` in the testing distribution and again `2.20` in the unstable distribution. Note that the `1.0.41` version number denotes a pre-merged `snap-confine`. The version available in the unstable distribution is already using the synchronised versions.

Upstream development is not actively tested on Debian. This is tracked as https://github.com/snapcore/snapd/issues/2553

Debian doesn't support confinement at this stage. This is caused by non-upstreamed patches to the Linux kernel that expand what apparmor is capable of. Those patches are being continuously merged and it is expected that Debian will be fully confined when the user chooses to enable Apparmor on their system.

### Essential Dependencies

| Component   | Version (Testing) | Version (Unstable) |
| ----------- |:-----------------:|:-------------------|
| kernel      | 3.10.0            | 4.8                |
| systemd     | 219               | 232                |
| libseccomp  | 2.3.1             | 3.3.1              |
| libselinux  | 2.5               | 2.10.95            |
| golang      | 1.6.3             | 1.7                |
| gcc         | 4.8.5             | 6.2.1              |

## Elementary

| Essential    | Data                                                             |
| -----------: | ---------------------------------------------------------------- |
| Version      | 2.17.1                                                           |
| Confinement  | apparmor                                                         |
| Automatic CI | indirectly, via ubuntu                                           |
| Bug reports  | [snapd](https://bugs.launchpad.net/ubuntu/+source/snapd)         |
|              | [snapd-confine](https://bugs.launchpad.net/ubuntu/+source/snapd) |

Since Elementary is a derivative of Ubuntu using the same binary packages pretty much everything that applies to Ubuntu is true for Elementary. Since the Loki release of elementary, snapd supports confinement based on apparmor.

##### Essential Dependencies in Elementary 0.4

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.4.0    |
| systemd     | 229      |
| libseccomp  | 2.2.3    |
| libapparmor | 2.10.95  |
| libselinux  | 2.4      |
| golang      | 1.6.2    |
| gcc         | 5.4.0    |

## Fedora

TBD

## Gentoo

TBD

## OpenSUSE

TBD

## RHEL

TBD

## Ubuntu

### Ubuntu 14.04

Snapd is not supported yet but work is under way to enable it.

As of 3rd of January 2017 the `libseccomp` library needs to be updated to unblock the release. This is tracked in bug 
[LP: #1653487](https://bugs.launchpad.net/ubuntu/+source/snap-confine/+bug/1653487)

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

##### Available version of snapd

There is no released version yet. Users that enable `trusty-proposed` can test `snapd` version `2.20.1~14.04`.

You can also get an up-to-date view and more at https://launchpad.net/ubuntu/trusty/+source/snapd

##### Essential Dependencies

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.4.0    |
| systemd     | 204      |
| libseccomp  | 2.1.0    |
| libapparmor | 2.8.95   |
| libselinux  | 2.2.2    |
| golang      | N/A      |
| gcc         | 4.8.2    |

The 14.04 build of snapd uses `gccgo` instead of `golang-go`. It shared the same kernel version with Ubuntu 16.04 through the LTS enablement kernel packages.

### Ubuntu 14.10

This release of Ubuntu has reached End-Of-Life status and will not receive further support.

### Ubuntu 15.04

This release of Ubuntu has reached End-Of-Life status and will not receive further support.

### Ubuntu 15.10

This release of Ubuntu has reached End-Of-Life status and will not receive further support.

### Ubuntu 16.04

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian

##### Available version of snapd

The released version of `snapd` is `2.17.1ubuntu1`. Users that enable `xenial-proposed` can test `snapd` version `2.20.1`. You can also get an up-to-date view and more at https://launchpad.net/ubuntu/xenial/+source/snapd

##### Essential Dependencies

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.4.0    |
| systemd     | 229      |
| libseccomp  | 2.2.3    |
| libapparmor | 2.10.95  |
| libselinux  | 2.4      |
| golang      | 1.6.2    |
| gcc         | 5.4.0    |

### Ubuntu 16.10

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian
with deviations on particular package uploads (packages are derived from the 16.04 release).

##### Available version of snapd

The released version of `snapd` is `2.17.1ubuntu1`. Users that enable `yakkety-proposed` can test `snapd` version `2.20.1`. You can also get an up-to-date view and more at https://launchpad.net/ubuntu/yakkety/+source/snapd

##### Essential Dependencies

| Component   | Version  |
| ----------- |:--------:|
| kernel      | 4.4.0    |
| systemd     | 229      |
| libseccomp  | 2.2.3    |
| libapparmor | 2.10.95  |
| libselinux  | 2.4      |
| golang      | 1.6.2    |
| gcc         | 5.4.0    |

### Ubuntu 17.04

Snapd is tested automatically with the autopkgtest system as well as with the spread system.

Packaging is maintained in the main git repository: https://github.com/snapcore/snapd/tree/master/debian
with deviations on particular package uploads (packages are derived from the 16.04 release).

##### Available version of snapd

The released version of `snapd` is `2.20.1+17.04ubuntu2`. You can also get an up-to-date view and more at https://launchpad.net/ubuntu/zesty/+source/snapd

# Other Operating Systems

## Windows 10 with Linux subsystem

Snappy is not supported in the Windows 10 Linux subsystem at this time.

## MacOS

Snappy is not supported on any version of MacOS at this time.