![](https://github.com/SmartPack/KernelProfiler/blob/master/banner.png)
### What is Kernel Profiler?
Welcome to Kernel Profiler wiki! Kernel Profiler is a free and open-sourced profile based kernel management utility, which allows kernel developers to provide predefined profiles to their users.

### Download
[<img src="https://play.google.com/intl/en_us/badges/images/generic/en-play-badge.png"
     alt=""
     height="80">](https://play.google.com/store/apps/details?id=com.smartpack.kernelprofiler)

### What are the requirements of Kernel Profiler?
- ROOT Access
- Kernel-level support

### Features of Kernel Profiler?
- Switch between profiles (no limit in number) provided by the kernel developer in one click (for users).
- Apply default profile, pre-defined by the developer or assigned by the user, on boot.
- Completely (almost) customise the interface of app in accordance with the kernel (for developers).
- Easily create profiles and necessary configuration file within the app (for developers).

### How to add Kernel Profiler support in a kernel
Kernel Profiler expects a configuration file (**kernelprofiler.json**) in a certain specific structure and one or more "**profiles**" (basically shell scripts) placed inside "**/data/kernel_profiler**".

### Structure of "**kernelprofiler.json**"
"**kernelprofiler.json**" necessarily contains a "**title**" string as well as a number of optional strings to properly identify a specific kernel. An example "**kernelprofiler.json**" can be found [here](https://raw.githubusercontent.com/sunilpaulmathew/android_kernel_oneplus_msm8998/oneplus/QC8998_Q_10.0_Beta/AnyKernel/ramdisk/kernel_profiler/kernelprofiler.json).

- "**title**": "_**Title of your kernel**_". The "**title**" should be a string from your kernel's "**uname -a**". It will be later matched on your user's devices, and also be displayed as app's main title. Please note that it is the only way of the app to distinguish a supported kernel and should be done carefully.

- "**description**": "**_A short description (in one line) about your kernel_**". Please note that the "**description**" string will be also displayed in the app along with the main title.

- "**default**": "**_The exact name of the default profile including ".sh" extension_**". Please note that the "**default**" profile will be executed on boot on a supported device.

- "**developer**": "_**The identity (name, pet name or anything similar) of the developer**_". Please note that the "developer" string will be displayed in the bottom part of the app along with a "©" symbol.

- "**support**": "_**A link to the discussion page or a support group of your kernel**_". Please note that the "**support**" string will be linked to the app's settings menu.

- "**donations**": "_**A link to send donations to the developer**_". Please note that the "**donations**" string will also be linked to the app's settings menu.

### Structure of "**profiles**"
Kernel Profiler considers any properly formatted shell script as a "**profile**". Optionally, the developer may add a line starting with "**# Description=**" somewhere in the "**profile**" so that the app will recognize and display it as the "**profile description**". An example "**profile**" can be found [here](https://raw.githubusercontent.com/sunilpaulmathew/android_kernel_oneplus_msm8998/oneplus/QC8998_Q_10.0_Beta/AnyKernel/ramdisk/kernel_profiler/Default.sh).

### How to integrate into an "**Anykernel**" zip
Adding the following lines into *<b>anykernel.sh</b>* after placing all the support files, such as a properly formatted *<b>kernelprofiler.json</b>* and one or more *<b>profile</b>* scripts, into *<b>ramdisk/kernel_profiler</b>*, allow you to inject Kernel Profiler support upon kernel installation.

>     if [ -e $ramdisk/kernel_profiler ]; then
>     	# Inject Kernel Profiler support
>     	if [ -e /data/kernel_profiler ]; then
>     		# Remove old files
>     		rm -rf /data/kernel_profiler/*
>     		mv $ramdisk/kernel_profiler/* /data/kernel_profiler/
>     	else
>     		mv ramdisk/kernel_profiler/ /data/
>     	fi
>     fi

The following commit shall be used for further reference
* [AnyKernel: Introduce Kernel Profiler support](https://github.com/sunilpaulmathew/android_kernel_oneplus_msm8998/commit/43dffe1d2de8c93ba852943a9eb9bf9649d47993)