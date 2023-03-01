The idea is to build a hackeable smart switch using an inexpensive and small epaper, open source components to drive it, and a small, but capable ESP32-C3 with WiFi and BLE on board.
There will be two hardware PCB's to support this goal:

1. **Mains power PCB** 220 AC to 3.3 DC converter with a Latch relay. This will provide as output, a stable 3.3 V for our second PCB, but also receive 2 signals to switch the relay ON and OFF. This could also be a solid state relay or any other thing, but we chose a latch because we like the sound and it also combines perfectly with our concept of "bistable". It just needs a 50 milliseconds pulse and consumes about 150 mA only in that moment to move the switch. 

![3D top-mains PCB](https://user-images.githubusercontent.com/2692928/222071579-93af7f46-0142-463e-ae38-8929769af300.png)

[Schematics PDF for mains power adapter](https://github.com/martinberlin/bistable-smart-switch/blob/master/Hardware/220AC-mini-C3-board/schematics/schematics.pdf)

2. The **epaper controller with touch** receives 3.3V from the mains power PCB and sends two output signals to move the latch relay. The e-paper power circuit and MCU will all run from this 3.3V source.

![3D-EPD-controller](https://user-images.githubusercontent.com/2692928/221372819-b073c4ca-4db9-41e4-89af-b4db8c9da878.png)

This second PCB comes in two flavors: **ESP32-C3** that is the basic switch, which will be cheaper to produce, and the S3 PRO version. From the C3 model we have already created 3 working PCBs and 2 were sold in release 1.0. The first release didn't have an RTC on board.

### Current epaper UX

1.0 version
![UX_1 0](https://user-images.githubusercontent.com/2692928/221985997-8ff6bd2f-2048-4eba-b413-f7fc10f1af3f.jpg)

Please note that the mission of this repository is to lay the most basic product UX but we are not going to work in doing a super fancy UX with different buttons and Tabs. That is your task, you can personalize this switch and make it yours, adding any background image or drawing you desire. This epaper has also a 4 gray mode but note that it leaves always an external black border black and it's also much slower than only monochrome.
This current design you can find in the branch **rainmaker**. Set your mian/CMakeFiles to use the app source: 

      set(app_sources "switch/rainmaker/cloud-switch.cpp")

Preview of Rainmaker UX

![Rainmaker-UX](https://user-images.githubusercontent.com/2692928/222072211-a73a70e4-88f2-4c63-86d0-96602d880c4d.jpeg)

### Why do you need an RTC in an ON / OFF switch ?

Users had requested a way to measure power consumption, not for the entire house, but just for the device that the switch controls. For that, we needed a real (accurate) clock that's independent of the MCU. We want to store precisely how long the lamp or device will be on and be aware of the date and hour. 
The idea is to send this information to a mobile App and also to reset the counter at the first day day of each month.
It will save each month's data and start the counter from 0 again. All of this information will be stored in the ESP32's Non Volatile Storage (NVS), so even if there is a power failure, it will retain the saved information.

The new release of the C3 version uses a PCF8563 RTC (Not as precise as the DS3231 and without an internal temperature sensor).
The ESP32-S3 version uses the DS3231 RTC. It has an ambient temperature to adjust the crystal drift and the temperature value can also be read by the ESP32. The temperature is not as accurate as a dedicated temperature sensor (it can be off by 2 or 3 ° Celsius), but it's a nice to have feature. The DS3231 also has a 1-second tick output pin which can be used by the micro-controller, or specific alarms can be set for a precise time/date.

### Why design another smart home device?

There are a lot of smart switches and devices in the market, just check JUNG.de or ZAMEL.com; there are many others. 
Where can you find one device that shares its full schematics, PCB design, firmware and plenty of ideas and examples as open source?
Well basically nowhere except some examples from **esphome.io** and other independent makers.

That's why we created this repository. We want to push ideas further and also innovate in the DIY market by doing designs that are both challenging and smart.

"Because we can" is the best reason - We have the knowledge and the resources to do it. That's the "why" reason to answer that question.