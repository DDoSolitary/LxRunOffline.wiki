There are two places where you can get a Ubuntu pre-installed disk image for installing BashOnWindows.

- Microsoft

  Microsoft provides Ubuntu pre-installed disk images for BashOnWindows. You can choose one of them to download.

  - **Ubuntu 14.04**:: http://go.microsoft.com/fwlink/?LinkID=730581 redirects to https://wsldownload.azureedge.net/14.04.5.3-server-cloudimg-amd64-root.tar.gz
  - **Ubuntu 16.04**:: https://go.microsoft.com/fwlink/?LinkID=827586 redirects to https://wsldownload.azureedge.net/16.04.2-server-cloudimg-amd64-root.tar.gz
  - **Ubuntu Icon**:: http://go.microsoft.com/fwlink/?LinkID=747853 redirects to https://wsldownload.azureedge.net/ubuntu.ico

- Ubuntu

  There is an official website where you can download Ubuntu Cloud Images. These images are for cloud hosting providers but work on the Windows Subsystem for Linux as well.

  First, visit `https://cloud-images.ubuntu.com/releases/{version}/release/`, `{version}` should be the version number or code name of the version of Ubuntu you need. In these pages, there are a lot of formats of disk images available, and two of them can be used for installing BashOnWindows.

  - Compressed tarballs

    Compressed tar files of the root filesystem, which are named `ubuntu-{version}-server-cloudimg-amd64-root.tar.gz`, are directly supported. Just choose one to download.

  - SquashFS

    Using the compressed tar files is really convenient, but they are no longer provided since the release of Ubuntu 16.10, so you have to convert the SquashFS files provided to compressed tar files. Following steps will help you to achieve this.

    - Prepare a PC with Linux installed. You can use Windows with BashOnWindows installed, too.

    - Download the SquashFS file of the version you need, they are named `ubuntu-{version}-server-cloudimg-amd64.squashfs `.

    - Run the following commands in the directory where the SquashFS file is saved. Then there will be a file named `ubuntu.tar.gz` created, which is exactly what we need.

      ````bash
      mkdir tmp
      unsquashfs -d tmp ubuntu-{version}-server-cloudimg-amd64.squashfs
      cd tmp
      tar czf ../ubuntu.tar.gz *
      cd ..
      rm -r tmp
      ````