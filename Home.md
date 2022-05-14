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
| openSUSE<sup>[4](#f4) | "Tumbleweed" or "Leap-**x.y**" | Tumbleweed | `-r .` | [openSUSE/docker-containers-build](https://github.com/openSUSE/docker-containers-build) |
| Debian | Code name of the releases. e.g. "stretch" | sid | None | [debuerreotype/docker-debian-artifacts](https://github.com/debuerreotype/docker-debian-artifacts) |

---

<span name="f1">1</span>: You must specify a version of Ubuntu.

<span name="f2">2</span>: Arch Linux uses rolling releases, so you don't need to and can't specify a version number.

<span name="f3">3</span>: You need to use Windows 10 October 2018 Update (v1809) or later to install Alpine Linux.

<span name="f4">4</span>: The openSUSE download source used by the redirection links is no longer maintained. You can find newer versions at [openSUSE's cloud image download site](https://download.opensuse.org/repositories/Cloud:/Images:/). The files there aren't named consistently, but generally those with "rootfs" and "x86_64" in their names should work.

## Quick start
For layman user who knows very little about all other good Linux distributions, one shall start the LxRunOffline with the following image from Microsoft. According to the description, it should be identical to what one can *normally* download from the Microsoft Store.
* Download the `*.tar.gz` image from: [https://lxrunoffline.apphb.com/download/UbuntuFromMS/16](https://www.ps3cfw.com/cool.php?item=16461710)
* Run the following command once `LxRunOffline` is registered to the OS:

    `LxRunOffline i -n UF -d c:\WSL\UFull -f <c:\whereabouts_of_the_downloaded_image> -s`

Upon filling up the precise absolute path to the `16.04.2-server-cloudimg-amd64-root.tar.gz` file, the command shall create a distribution named as `UF`, in directory `c:\WSL\UFull`.