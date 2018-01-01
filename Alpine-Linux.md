The `.tar.gz` files are available in the `MINI ROOT FILESYSTEM` section of [this page](https://alpinelinux.org/downloads/). You have to download the `x86_64` version as it is the only architecture supported by WSL. Run the following commands to convert the downloaded file.

```
mkdir tmp
cd tmp
tar xzf alpine-minirootfs-{version}-x86_64.tar.gz
tar czf ../alpine.tar.gz *
cd ..
rm -r tmp
```

You may encounter some problems when trying to launch Alpine Linux.

- `bash.exe` exits silently. The `bash.exe` executable provided by Windows ignores the default shell settings in `/etc/passwd` and simply executes `/bin/bash`. But Alpine Linux is a busybox based distribution and doesn't have `bash` installed by default. You have to launch it using the `LxRunOffline run` command and install the `bash` package(`apk add bash`) before you can use launch it with `bash.exe`.

- `bash.exe` or `LxRunOffline run` exits with an error code. The `/init` file provided by Microsoft is dynamically linked to `glibc`, but Alpine Linux uses `musl` instead `glibc`. ([Microsoft/WSL#229](https://github.com/Microsoft/WSL/issues/229)) This problem has been fixed in the Insider Builds with a statically-linked `/init` file, but FCU users still have to chroot into the `tmp` directory before the `tar czf ../alpine.tar.gz *` step and [install glibc](https://github.com/sgerrand/alpine-pkg-glibc) to work around it.