The idea is to build a hackeable smart switch using an inexpensive and small epaper, open source components to drive it, and a small but capable ESP32-C3 with WiFi and BLE on board.
There will be two hardware PCB's to support this goal:

1. **Mains power PCB** 220 AC to 3.3 DC converter with a Latch relay. This will provide as output stable 3.3 V for our second PCB but also receive 2 signals to move the relay between ON / OFF position. This could be also a solid state relay or any other thing, but we choose a latch because we like the sound and also being our concept "bistable" this combines perfectly with it, just needs a 50 milliseconds pulse and consumes about 150 mA only in that moment to move the switch. 

![3D-mains-power](https://user-images.githubusercontent.com/2692928/221372751-562f9575-4f89-46e7-bdba-bc4e5990be3c.png)

2. The **epaper controller with touch** receives from the Mains power PCB the 3.3V input to feed directly the MCU, without going to the LDO, and also the rest of the circuit like the SPI adapter with the electronic boost-circuit to help display raise the voltages it needs.

![3D-EPD-controller](https://user-images.githubusercontent.com/2692928/221372819-b073c4ca-4db9-41e4-89af-b4db8c9da878.png)

This second PCB comes in two flavours: C3 that is the basic switch, which will be cheaper to produce, and the S3 PRO version. From the ESP32-C3 we already got 3 PCBs working and 2 where sold of release 1.0. This first release didn't have an RTC on board.

### Why on earth you will put an RTC into an ON / OFF switch

That's a great question because that we also asked ourselves. But there where users asking to measure consumption, not house overall measurements, but for the device that the switch controls itself. And for that we need a real clock that ticks it's not enough to have the micro-controller. Because we want to store precisely how long the lamp or device will be on and also we want to be aware of the date and hour. 
Because the idea is to send this also to a mobile App and also to reset the counter every 1st day of the month at 00:00 hours.
Then it will save the last month and start the counter from zero. All this will be stored in ESP32 Non Volatile Storage or so called NVS, so even if there is a power shortcut, it keep on the count from where it was before.

The new release has a PCF8563 RTC in the C3 model (Not so precise and without internal thermometer)
The ESP32-S3 version has a DS3231 RTC so it has a calibrated crystal and can provide also temperature readings wherever it's installed. Although is not a great thermometer and can have a difference of 2 or 3 ° Celsius with a real one, is a nice to have feature, and also should tick exactly every second and send that signal to the micro-controller.

### Why to design just another smart home device

That's also a good one, because there are a lot of smart switches and devices, just check JUNG.de or ZAMEL.com there are many others. 
But where you will find one device that exposes all Schematics, PCB designs, Firmware and all the rest of ideas and examples, in an open source way so you can make your own version?
Well basically nowhere.

That's why we created this repository. Because we want to push ideas further and also innovate in the DIY market, doing designs that are challenging and smart.

Because we can, we have the knowledge and the resources to do it. That's the "why" reason to answer that question