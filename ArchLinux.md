At first, go to [ArchLinux Download page](https://www.archlinux.org/download/) or ArchLinux mirror in kernel.org `https://mirrors.kernel.org/archlinux/iso/{version}/`. {version} should be the release date of ArchLinux you need. Choose the latest version. Download the ISO file or .tar.gz file. Always match the provided MD5 or SHA1 checksum with your downloaded file. Now there are two ways to install ArchLinux.

* From compressed tarballs:

Download compressed tar.gz files of the root filesystem, which are named `archlinux-bootstrap-{version}-x86_64.tar.gz`. But these are not directly used. So run these commands to make a new one from it. 

```
tar -xzf archlinux-bootstrap-{version}-x86_64.tar.gz
cd root.x86_64/
tar -czf ../ArchLinux.tar.gz *
cd ..
rm -r root.x86_64/
```

* From ISO file:

Download the iso files which are named `archlinux-{version}-x86_64.iso`. Mount the iso file and extract the SquashFS file named `AIROOTFS.SFS` in `\ARCH\X86_64\` folder. Now follow the same command as [before](https://github.com/DDoSolitary/LxRunOffline/wiki/Ubuntu).


### Further Reading:
* ArchLinux on WSL:: https://wiki.archlinux.org/index.php/Install_on_WSL


<!--END_26_lines-->
