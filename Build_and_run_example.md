## Example 1: Build and run `hello_world` example

### Build `hello_world` application:
> cd freertos-tn/boards/${board_name}/demo_apps/hello_world/armgcc/

> ./build_release.sh

Copy binary file to 1st FAT partition of eMMC:

> cp ./release/hello_world.bin ${FAT partation}

### Run hello_world example

In u-boot prompt:
> fatload mmc 0:1 0x7e0000 hello_world.bin

> dcache flush

> bootaux 0x7e0000

On the cortex-m4 debug console, you should see the following output :
Hello World!