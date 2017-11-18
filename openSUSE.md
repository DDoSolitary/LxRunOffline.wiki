To get compressed RootFS tarball of openSUSE distribution, there are generally three ways. But all of the openSUSE versions may not work well with WSL.

* Microsoft: 

In this [Windows Server Installation Guide](https://msdn.microsoft.com/en-us/commandline/wsl/install-on-server) of WSL blogs, Microsoft mention direct links of those tarballs. For openSUSE, go to https://aka.ms/wsl-openSUSE-42 which redirects to the direct link https://wslstorestorage.blob.core.windows.net/wslblob/openSUSE-42_v1.appx and download that .appx file. Open that Appx file with [7ZIP](http://www.7-zip.org/) and extract _install.tar.gz_ file to install with LxRunOffline.

* Docker Base:

From this [openSUSE dockerfile](https://github.com/docker-library/official-images/blob/master/library/opensuse/) one can get the GitHub repository link https://github.com/openSUSE/docker-containers-build.git and then go to that link. Change the repo branch to like `openSUSE-{version}`, go to docker folder, download the file named as `openSUSE-{version}.tar.xz`. Convert the tar.xz file to .tar.gz using the commands below:

```
tar -xf openSUSE-{version}.tar.xz
mv openSUSE-{version}.tar.xz ../
tar -czf ../openSUSE.tar.gz *
rm -rf *
```

* OpenStack rootfs:

Alternatively get the compressed tarball from link like `http://download.opensuse.org/repositories/Cloud:/Images:/{version}/images/openSUSE-{version}-OpenStack-rootfs.x86_64.tbz`. Where {version} should be the latest one. Also convert that to .tar.gz using the following commands:

```
bzip2 -dk openSUSE-{version}-OpenStack-rootfs.x86_64.bz2
mv openSUSE-{version}-OpenStack-rootfs.x86_64.bz2 ../
tar -xf openSUSE-{version}-OpenStack-rootfs.x86_64
mv openSUSE-{version}-OpenStack-rootfs.x86_64 ../
tar -czf ../openSUSE.tar.gz *
rm -rf * 
```
<!--END-->