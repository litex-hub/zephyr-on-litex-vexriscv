Zephyr-on-litex-vexriscv
========================

Zephyr on LiteX VexRiscv is a LiteX SoC builder for the `litex_vexriscv` platform in Zephyr. It should work on any board supported in Litex.

Prerequisites
------------

Install Migen/LiteX and the LiteX’s cores:
```bash
wget https://raw.githubusercontent.com/enjoy-digital/litex/master/litex_setup.py
chmod +x litex_setup.py
./litex_setup.py --init --install --user (--user to install to user directory) --config=(minimal, standard, full)```
```

For Digilent Arty board:
------------------------

* Build/Flash the bitstream:
```bash
./litex-boards/litex_boards/targets/digilent_arty.py --build --load --timer-uptime --csr-json csr.json
```

* Generate the dts and config overlay:
```bash
./litex/litex/tools/litex_json2dts_zephyr.py --dts overlay.dts --config overlay.config csr.json
```

* Build Zephyr Application:
```bash
west build -b litex_vexriscv <Path-Zephyr-SDK>/samples/<app> -DDTC_OVERLAY_FILE=/<path>/overlay.dts
```

Resulting binary is `build/zephyr/zephyr.bin`.

* Flash the Application: 
```bash
litex_term /dev/ttyUSB1 --kernel=build/zephyr/zephyr.bin --serialboot
```

For simulation with litex_sim :
-------------------------------

* Build simulation bitstream:
```bash
litex_sim --integrated-main-ram-size=0x10000 --cpu-type=vexriscv --timer-uptime --no-compile-gateware
```

* Generate the dts and config overlay:
```bash
litex/litex/tools/litex_json2dts_zephyr.py --dts overlay_sim.dts --config overlay_sim.config build/sim/csr.json
```

* Build Zephyr Application:
```bash
west build -b litex_vexriscv <Path-Zephyr-SDK>//samples/hello_world -DDTC_OVERLAY_FILE=/<path>/overlay_sim.dts
```

* Simulate the Application:
```bash
litex_sim --integrated-main-ram-size=0x10000 --cpu-type=vexriscv --timer-uptime --ram-init=build/zephyr/zephyr.bin
```

