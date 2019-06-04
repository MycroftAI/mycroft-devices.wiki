To build this for the target platform the aarch64-linux-gnu-* tools are needed as well as the u-boot source code

Clone the arm-trusted-firmware and build it

```
git clone https://github.com/ARM-software/arm-trusted-firmware
cd arm-trusted-firmware
make CROSS_COMPILE=aarch64-linux-gnu- PLAT=sun50i_h6 DEBUG=1 all
cd ..
```

Clone the u-boot repo and enter the u-boot directory

```
git clone https://github.com/u-boot/u-boot
cd u-boot
```

Then to build for the Pine H64 card run

```sh
cp ../arm-trusted-firmware/build/sun50i_h6/debug/bl31.bin .
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=aarch64
make pine_h64_defconfig
make
```


This should result in the binary `u-boot-sunxi-with-spl.bin`