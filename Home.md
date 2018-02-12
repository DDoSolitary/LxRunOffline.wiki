You can download tar files required for installation from
```
https://lxrunoffline.apphb.com/download/{distro}/{version}
```
, where `{distro}` is the name of the distro you want and `{version}` is the optional version number. Note that though you're accessing the domain `lxrunoffline.apphb.com`, this project doesn't provide tar files to download and you'll be redirected to download files maintained by others.

Here is a list of supported distros and related information.

| {distro} | Possible `{version}` values | Default `{version}` value if not specified | Additional argument required for `LxRunOffline install` | Download source |
| - | - | - | - | - |
| Ubuntu | Code name of the releases. e.g. "xenial" | N/A<sup>[1](#f1)</sup> | None | [tianon/docker-brew-ubuntu-core](https://github.com/tianon/docker-brew-ubuntu-core) |
| UbuntuFromMS | "14" or "16" | N/A<sup>[1](#f1)</sup> | None | Microsoft |
| ArchLinux | N/A<sup>[2](#f2)</sup> | N/A | `-r root.x86_64` | http://mirrors.kernel.org/archlinux/ |
| Alpine<sup>[3](#f3) | "edge" or "v**x.y**" | edge | `-r .` | http://dl-cdn.alpinelinux.org/ |
| Fedora | "rawhide" or version number | rawhide | `-r .` | [fedora-cloud/docker-brew-fedora](https://github.com/fedora-cloud/docker-brew-fedora) |
| openSUSE | "Tumbleweed" or "Leap-**x.y**" | Tumbleweed | `-r .` | [openSUSE/docker-containers-build](https://github.com/openSUSE/docker-containers-build) |
| Debian<sup>[4](#f4)</sup> | Code name of the releases. e.g. "stretch" | sid | None | [debuerreotype/docker-debian-artifacts](https://github.com/debuerreotype/docker-debian-artifacts) |

---

<span name="f1">1</span>: You must specify a version of Ubuntu.

<span name="f2">2</span>: Arch Linux uses rolling releases, so you don't need to and can't specify a version number.

<span name="f3">3</span>: The downloaded file requires [[addtional steps|Alpine Linux]] to be used.

<span name="f4">4</span>: You have to use the [dev releases](https://ci.appveyor.com/project/DDoSolitary/lxrunoffline/build/artifacts) to be able to install Debian.