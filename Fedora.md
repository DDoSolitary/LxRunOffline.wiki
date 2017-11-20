To get compressed RootFS tarball of Fedora distribution, there are generally three ways as follows:

* Docker Base:

From this [Fedora dockerfile](https://github.com/docker-library/official-images/blob/master/library/fedora/) one can get the GitHub repository link https://github.com/fedora-cloud/docker-brew-fedora.git and then open that link. Change the repository branch to latest version number, go to `x86_64` folder, download the file named as `fedora-{version}-x86_64-{date}.tar.xz`. Hence the direct link will be `https://raw.githubusercontent.com/fedora-cloud/docker-brew-fedora/{version}/x86_64/fedora-{version}-x86_64-{date}.tar.xz`. `{version}` and `{date}` should be the latest one. Convert the .tar.xz file to .tar.gz using the commands below:

```
tar -xf fedora-{version}-x86_64-{date}.tar.xz
mv fedora-{version}-x86_64-{date}.tar.xz ../
tar -czf ../Fedora.tar.gz *
rm -rf *
```

* Fedora Project:
 
 Alternatively get the compressed tarball from [Fedora Project](https://download.fedoraproject.org). The direct link will be `https://download.fedoraproject.org/pub/fedora/linux/releases/{version}/Docker/x86_64/images/`. {version} should be the latest one. Download the file named as `Fedora-Docker-Base-{version}.x86_64.tar.xz`. There is also a mirror in kernel.org `https://mirrors.kernel.org/fedora/releases/{version}/Docker/x86_64/images/` and file name will be same as before. {folder} will be any random numbered folder. Then convert that to .tar.gz using the following commands:

```
tar -xf Fedora-Docker-Base-{version}.x86_64.tar.xz
mv Fedora-Docker-Base-{version}.x86_64.tar.xz ../
rm *
cd {folder}/
mv layer.tar  ../
cd ../
rm -r {folder}
tar -xf layer.tar
mv layer.tar ../
tar -czf ../Fedora.tar.gz *
rm -rf *
```

<!--END-->
