Currently, a .tar.gz file for Alpine Linux requires additional steps to make it work with LxRunOffline and WSL.

Run the following commands in a Linux environment (it can be just a WSL installation of another distro) and run the following commands. Assume `alpine.tar.gz` is the name of the file you downloaded.

```sh
mkdir tmp
tar xzf alpine.tar.gz -C tmp
cd tmp
mount --bind /dev dev
mount --bind /sys sys
mount --bind /run run
mount -t proc proc proc
chroot . /bin/sh

# This section is only required if you're NOT using Insider Preview builds of Windows.
# https://github.com/Microsoft/WSL/issues/229
apk add ca-certificates wget
wget -P /etc/apk/keys/ https://github.com/sgerrand/alpine-pkg-glibc/raw/master/sgerrand.rsa.pub
echo "https://apkproxy.herokuapp.com/sgerrand/alpine-pkg-glibc" >> /etc/apk/repositories
apk update
apk add glibc

# Currently this section is required for ALL versions of Windows.
# https://github.com/Microsoft/WSL/issues/2372#issuecomment-364539549
apk add bash

exit

umount dev sys run proc
tar czf ../alpine-new.tar.gz .
cd ..
rm -r tmp
```

Now a file named `alpine-new.tar.gz` has been created, which is ready to be installed by LxRunOffline.