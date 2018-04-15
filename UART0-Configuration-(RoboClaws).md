To configure UART0, we need to modify the device tree as stated [here](https://devtalk.nvidia.com/default/topic/1025894/jetson-tx2/uart1-acts-as-default-debug-port-on-tx2-r28-1/post/5220368/#5220368). Start by installing the device tree compiler with `sudo apt-get install device-tree-compiler`. Then, run the command 

`dtc -I dtb -O dts -o ~/extracted.dts 64_TX2/Linux_for_Tegra_tx2/kernel/dtb/tegra186-quill-p3310-1000-c03-00-base.dtb` 

to decompile the device tree blob.

Make the following change to use UART0 preferentially as High Speed UART:

```
    serial@3100000 {
+       compatible = "nvidia,tegra186-hsuart";
-       compatible = "nvidia,tegra20-uart", "nvidia,tegra186-hsuart";
        #stream-id-cells = <0x1>;
        ...
        phandle = <0x80>;
    };
```

then recompile using

`dtc -I dts -O dtb -o 64_TX2/Linux_for_Tegra_tx2/kernel/dtb/tegra186-quill-p3310-1000-c03-00-base.dtb
~/extracted.dts`.

Next, we need to turn off logging. We open `64_TX2/Linux_for_Tegra_tx2/p2771-0000.conf.common` and change

```
ROOTFSSIZE=28GiB;
+   CMDLINE_ADD="console=tty1 OS=l4t fbcon=map:0 net.ifnames=0";
-   CMDLINE_ADD="console=ttyS2,115200n8 console=tty1 OS=l4t fbcon=map:0 net.ifnames=0";
target_board="t186ref";
```

Lastly, open `64_TX2/Linux_for_Tegra_tx2/bootloader/tegra186-mb1-bct-misc-si-l4t.cfg` and modify 

```
##### debug variables #####
-   debug.uart_instance = 0;
+   debug.uart_instance = 2;
##### sw_carveout variables #####
```

in order to ensure UART0 doesn't receive debug information. Finally, put the Jetson in recovery mode and reflash the device tree by running

`sudo ./flash.sh -r -k kernel-dtb jetson-tx2 mmcblk0p1`.

After pressing the reset button, the Jetson should happily spring to life, now ready to communicate over UART0. To test this, connect pins 8 and 10 on J21 using a jumper cable. Then in one terminal, run

`cat < /dev/ttyTHS0`

and in the other, run

`echo "Hello, World!" > /dev/ttyTHS0`.

The text `Hello, World!` should appear in the first terminal. Congrats, UART0 (TX: pin 8, RX: pin 10 on the development board) is now ready for communication!