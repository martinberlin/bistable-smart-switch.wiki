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

We will be implementing Rainmaker examples in the next days and weeks, which will feature much more than an OFF / ON switch.

Stay tuned.