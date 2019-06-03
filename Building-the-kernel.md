!!! Very WIP !!!

Fetch the [Linux v5.1 kernel](https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.1.6.tar.xz)

Apply patch (?)

Copy config (armbian config?) to .config in root of the kernel folder

To build the kernel run

```sh
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
make
```


Possible other config: https://github.com/Icenowy/linux/blob/h6-init/arch/arm64/configs/defconfig
