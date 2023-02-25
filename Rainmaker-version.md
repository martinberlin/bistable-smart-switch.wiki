[ESP Rainmaker](https://rainmaker.espressif.com/) is an IOT cloud software, firmware component and App (Android, I-Phone) that you can use to control Espressif devices for anything but in our case specially to make smart-home switches.

At the moment we will leave the implementation in a branch of this repository: rainmaker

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

But that there are only the components that ESP Rainmaker examples use as submodules. Then there are another ones that are required but are not linked in this dynamic way using git repositories:

* app_wifi
* esp_rainmaker
* esp_schedule
* qrcode

This ones will be added making copies of them which is quite bad, since if they are updated, we have no way to resync it with mother repository. There will be a day where this will be easier to achieve but we still didn't arrived to that distant future.

We will be implementing Rainmaker examples in the next days and weeks, which will feature much more than an OFF / ON switch.

Stay tuned.