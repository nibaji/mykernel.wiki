# To get your Kernel with mykernel

## Set up Ubuntu
64 bit Ubuntu system is required.
To setup, 
<pre><code> sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev libgl1-mesa-dev libxml2-utils xsltproc unzip libssl-dev bs </code></pre>

***
## Get the device codename
This is not hard. In fact, this step shall be skipped by the user by simply pressing enter by not giving any other input while compiling with mykernel script. But codename is useful in finding defconfig in your source. To know the codename of your android device, refer [ this ](https://support.google.com/googleplay/answer/1727131?hl=en)pdf or csv under **Full list of supported devices**

***
## Get your kernel sources
If your have official support of [Lineage OS](https://github.com/LineageOS), you surely have compilable, bootable kernel source. Search their [sources](https://github.com/LineageOS) to get your kernel source. Else if your device is backed by developers, try their kernel source.

Some vendors like [Asus](https://www.asus.com/support/), [Google](https://android.googlesource.com/kernel/msm/) release kernels for every release. Some vendors like [Sony](https://github.com/sonyxperiadev/kernel) do kernel development till the chipset is alive.

For beginners I suggest using kernel source from [Lineage OS](https://github.com/LineageOS) or from other developers backing your device or from other ROM projects that has your device's kernel source. Because they are proven to be bootable.

***
## Know your defconfig
For arm64 devices, defconfig is found in your kernel source's `arch/arm64/configs` directory. Finding the one that's used by the source maintainer is the only task now.

defconfig name is usually `DeviceCodename_defconfig` or `DeviceCodename-perf_defconfig`

If there is only `DeviceCodename-perf_defconfig`, it's the one that developer using for his projects. But if there is both `DeviceCodename_defconfig` and `DeviceCodename-perf_defconfig`, it should usually be `DeviceCodename_defconfig` as developer might have kept stock stuff upto `DeviceCodename-perf_defconfig` and developed it by generating `DeviceCodename_defconfig`.

Some developers maintain differently named defconfig. See for their kernel name and find your defconfig. Also some ROM projects have similar approach, they usually have defconfig with their ROM name appended.

***
## Choose a cross compiler
For beginners, you just need to know only one thing about cross compiler versions to use mykernel script. GCC 7+ needs [upto 4 commits](https://github.com/nathanchance/gcc-prebuilts/blob/master/README.md) on top of your source for it to compile and boot. Read [this](https://github.com/nathanchance/gcc-prebuilts/blob/master/README.md) and pick the required linked commits. And use any of these 3 cross compilers.
* [ARM's GCC 8.2](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
* [Bootlin Bleeding edge GCC 8.2](https://toolchains.bootlin.com/)
* [Linaro GCC 7.3.1](https://www.linaro.org/downloads/)

Or if you chose to ignore gcc7+ we have 2 other cross compilers.
* [AOSP - GCC 4.9](https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9)
* [Bootlin Stable GCC 6.4](https://toolchains.bootlin.com/)

***
## Run the script
Clone the repo
<pre><code> git clone https://github.com/nibaji/mykernel </code></pre>
Now move to the cloned folder and run the script
<pre><code> cd mykernel
./build-mykernel.sh </code></pre>
Get ready with your choices to get your kernel compiled with mykernel script. :+1: 