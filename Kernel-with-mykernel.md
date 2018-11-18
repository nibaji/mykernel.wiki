# **mykernel**
  mykernel is a script to create arm64 linux kernel images, zipped and ready to be flashed via recovery.

***
## Necessary things to get started

* a linux system (Preferrably [Ubuntu](https://www.ubuntu.com/download/desktop) for beginners) with depending packages installed, connected to the internet
* device codename
* kernel source
* defconfig for the device
* decision on cross compiler to be used
* patience

***
## Setting up Ubuntu
64 bit Ubuntu system is required.
To setup, 
<pre><code> sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev libgl1-mesa-dev libxml2-utils xsltproc unzip libssl-dev bs </code></pre>