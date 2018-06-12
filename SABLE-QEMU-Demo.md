# Instructions for using the pre-built QEMU Image & virtual TPM:

If you want to try out SABLE, we have a pre-built QEMU image / virtual TPM that can do so @ https://www.mediafire.com/#1x3oxfmmtmz37


### Build SABLE develop environment.

The document is written for building SABLE on a linux host operating system, all instructions below are all tested and passed on Ubuntu 17.10.

We refer to each SABLE-wrapped GRUB2 menu entry as a SABLE-Enabled Configuration (SEC).

1. (For TPM1.2 Development) Download (Git clone) all required components 
*  Qemu-svm-tpm (https://github.com/CriticalTechnologiesInc/qemu-tpm-svm)
*  libtpms - https://github.com/stefanberger/libtpms
*  swtpm - https://github.com/stefanberger/swtpm
*  SABLE  - https://github.com/CriticalTechnologiesInc/SABLE
*  Shell files (init_tpm.sh, resume_tpm.sh, qemu.sh, mount_ubuntu.sh, umount_ubuntu.sh)

Recommend put all shell files within the same directory with your qemu disk image (which will be created at  a later step).

You can also consult the documents below for detailed introduction of each component.
*  SABLE: sable/README
*  libtpms: libtpms/README & libtpms/INSTALL
*  swtpm: swtpm/README & swtpm/INSTALL
*  qemu: https://wiki.qemu.org/Hosts/Linux

2.  Build and config all required components

2.1 Build and use qemu-svm-tpm on the host machine

2.1.1 Build

Ubuntu seems not install gtk by default, please check if gtk is installed, the configure will just simply build qemu without GUI if gtk is missing. Install all missing libraries it requires (missing libraries will cause ../configure terminate with error, so just install what causes it terminates).

$ cd path/to/qemu

$ mkdir build

$ cd build

$ ../configure --disable-werror --target-list=x86_64-softmmu --enable-gtk

$ make

$ sudo make install

--disable-werror: The orignal configure enabled Werror, which will cause any warning in make process be treat as error -target-list=x86_64-softmmu: Only build the useful target.

2.1.2 Install virtual OS in qemu

    1. These steps are not needed as a pre-built image is included in this package

2.2 Build and install libtpms & swtpm on the host machine

Build and install libtpms first, then swtpm. Install all missing libraries they require (same process as build and install 
QEMU).

2.2.1 Build and install libtpms

$ cd path/to/libtpms

$ ./bootstrap.sh

$ ./configure [--with-openssl]

$ make

$ sudo make install

Use --with-openssl if configure complains about missing crypto dependencies.
--with-openssl: If "./configure" fails with message: "nss-softokn-freebl-devel/libnss3-dev is missing blapi.h", use openssl instead. see more about this issue here

2.2.2 Build and install swtpm

$ cd path/to/swtpm

$ ./bootstrap.sh

$ ./configure --with-openssl

$ make

$ sudo make install

You do not need to run make check in installation (though swtpm/INSTALL say you should) and it is fine if some tests fail.

2.3 Config & Use SABLE

2.3.1 Resume TPM using swtpm

As this package includes a pre-built virtual TPM, each time you launch QEMU, run resume.sh before hand.

2.3.2 Configure OS in qemu

    1. To launch QEMU with TPM, run qemu_start_emu.sh or qemu_start_virtual.sh
NOTE: For SABLE to reliably work, the environment must be emulated rather than virtualized. We include scripts to start both ways (qemu_start_emu and qemu_start_virtual – however, only qemu_start_emu supports SABLE)

Possible failure:
    • "qemu-system-x86_64: drive with bus=0, unit=0 (index=0) exists": You have parameter error in your command, check if there is missing '-' or ' '.

    • "cannot access TPM device using '/dev/vtpm0': No such file or directory": Run "sudo ./resume_tpm.sh" again, and run "ls /dev/" see if "vtpm0" is in /dev, remember run resume_tpm.sh everytime before run qemu.sh

    • "Error: CUSE TPM was requested, but probing failed": Make sure the string after "path=/dev/" in the command you run is identical to "VTPM_NAME" in init_tpm.sh. If you contiunously encounter this error, try go through the instructions in README of swtpm (from line 64 to 96, and you just need to initialize one).

    • "gtk initialization failed": run xhost + first, just like what written in the qemu.sh.

    • "<Any other weird issue>": A reboot may help, not kidding.

    2. Config OS in qemu: (In qemu's virtual OS) Install tpm-tools: sudo apt-get install tpm-tools (in ubuntu / Debian) (In qemu's virtual OS) Define a space for SEC on tpm by using tpm-tools:

The descriptions of parameters above can be found in sable/README.

2.3.3 Use SABLE

Once an SEC has been configured, the user can attempt a trusted boot. Select the SEC from the GRUB2 menu as in the Configuration step, but this time strike the 'n' key when prompted to initiate a trusted boot. SABLE will measure the boot components, and attempt to unseal the passphrase. The user must additionally enter the following credentials: - The passphrase authdata - The SRK password Then the passphrase will be displayed to the user if and only if the boot configuration is valid, AND the provided credentials were correct. If the user recognizes the passphrase as the one associated with the SEC, he/she types "YES" in all capitals to proceed with the boot.