## Example 1: Build and run `hello_world` example

### Build `hello_world` application:
First, ensure you export the environment variable `ARMGCC_DIR` which is pointed to directory of tool chain.  

> cd freertos-tn/boards/${board_name}/demo_apps/hello_world/armgcc/

> ./build_release.sh

Copy binary file to 1st FAT partition of eMMC:

( Please refer to [Use UMS to Update kernel and resize partition](https://github.com/TechNexion/u-boot-edm/wiki/Use-UMS-to-Update-kernel-and-resize-partition) )
> cp ./release/hello_world.bin ${FAT partation}

### Run `hello_world` example

In u-boot prompt:

Choose to load dts with cortex-m4 support.
> setenv fdt_file imx8mq-pico-pi-m4.dtb

> setenv m4image hello_world.bin

> run m4boot


On the cortex-m4 debug console, you should see the following output :
![m4_example_helloworld_result.png](images/example/m4_example_helloworld_result.png)

