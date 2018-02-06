At first, go to [ArchLinux Download page](https://www.archlinux.org/download/) or ArchLinux mirror in kernel.org `https://mirrors.kernel.org/archlinux/iso/{version}/`. {version} should be the release date of ArchLinux you need. Choose the latest version. Download the .tar.gz file. Always match the provided MD5 or SHA1 checksum with your downloaded file. Now there are two ways to install ArchLinux.

* From compressed tarballs:

Download the compressed tar.gz file of the root filesystem, which is named `archlinux-bootstrap-{version}-x86_64.tar.gz`. It can be installed with `LxRunOffline install -n {name} -f path\to\archlinux-bootstrap-{version}-x86_64.tar.gz -r root.x86_64 -d path\to\installation\directory`.

* From ISO file:

Download the iso files which are named `archlinux-{version}-x86_64.iso`. Mount the iso file and extract the SquashFS file named `AIROOTFS.SFS` in `\ARCH\X86_64\` folder. Now follow the same command as [before](https://github.com/DDoSolitary/LxRunOffline/wiki/Ubuntu).
