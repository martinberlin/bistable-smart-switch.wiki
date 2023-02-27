[ESP Rainmaker](https://rainmaker.espressif.com/) is an IOT cloud software, firmware component and App (Android & iPhone) that you can use to control Espressif devices for anything but in our case specially to make smart-home switches.

At the moment we will leave the implementation in a branch of this repository: [rainmaker](https://github.com/martinberlin/bistable-smart-switch/tree/rainmaker)

**IMPORTANT: ** For iPhone users the latest [version 2.10.0](https://twitter.com/martinfasani/status/1629585213163552770) has an outdated Certificate and it won't work correctly (Pairing or even listing your current devices. Please use an Android device with version >= 2.10.1 where this is already fixed until they update the App Store version with a fixed release.

Since it will add some submodules and components which at least in the C3 version will leave a very small room for your own program.

Components currently needed for Rainmaker are this ones (Extracted from .gitmodules)

```
[submodule "components/rmaker_common"]
	path = components/rmaker_common
	url = https://github.com/espressif/esp-rainmaker-common.git
[submodule "components/json_parser/upstream"]
	path = components/json_parser/upstream
	url = https://github.com/espressif/json_parser.git
[submodule "components/json_generator/upstream"]
	path = components/json_generator/upstream
	url = https://github.com/espressif/json_generator.git
```

QUICK NOTE about this: **json_parser** is a light weight JSON parser built on top of [jsmn](https://github.com/zserge/jsmn). When I included this components initially got this error:

components/json_parser/upstream/src/json_parser.c:23:10: fatal error: jsmn/jsmn.h: No such file or directory

I had to go to the directory and make a: git submodule update --init --recursive
But I guess this is not needed if you do that recursive fetching of the components at the very beginning. Just add this note so you are aware that some of the components might have their own dependencies.

But that there are only the components that ESP Rainmaker examples use as submodules. Then there are another ones that are required but are not linked in this dynamic way using git repositories:

* app_wifi
* esp_rainmaker
* esp_schedule
* qrcode

This ones will be added making copies of them which is quite bad, since if they are updated, we have no way to resync it with mother repository. There will be a day where this will be easier to achieve but we still didn't arrived to that distant future.

### Additional Technotes

After adding all this submodules and required files I still got this error when building:

undefined reference to `esp_ble_gap_start_advertising'

This klinged a bell in my old brain. And it's that it seems this functions are only available in BLE 4.2 so if that happens please do a menuconfig:

→ Component config → Bluetooth → Bluedroid Options

**And enable the BLE 4.2 features**

After that error come the last one of the day:
Error: app partition is too small for binary bistable-smart-switch.bin size 0x18df50:
  - Part 'factory' 0/0 @ 0x10000 size 0x100000 (overflow 0x8df50)

Remember that adding Rainmaker to your Firmware will take a big piece of Flash resources and RAM since as you've seen before a lot of components including BLE, WiFi, Json parsing, generating and others. 
Make sure to increase flash size to the maximum allowed by your MCU and also to add a proper custom partitions.csv to suit the program size.

We will be implementing Rainmaker examples in the next days and weeks, which will feature much more than an OFF / ON switch.

### Research links

[ESP Rainmaker claim process](https://rainmaker.espressif.com/docs/claiming.html)