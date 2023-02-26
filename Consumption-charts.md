In this page we are going to document Consumption.
Which is really important for us since we want to make a Smart-switch that consumes the least as possible and you don't note it in the electricity bill.

This first tests where made using the S3 prototype, the final PCB is still not sent to production, is expected to consume more than C3 since it has 2 LX7 Cores.

**Prototype Hardware**

ESP32-S3 N8 with 2 MB PSRAM with SPI 2.7” epaper display connected + touch + RTC (both I2C peripherals) not sleeping after refresh 
Avg: 50mA at 3.3V peaks of 80mA when SPI data transmission takes place

**Program built:** main/switch/getting-started/[on-off-switch.cpp](https://github.com/martinberlin/bistable-smart-switch/blob/master/main/switch/getting-started/on-off-switch.cpp) No WiFi or BLE active, just touch pooling to see if there are any events (TOUCH_INT on Low)

![Consumption-S3-basic](https://user-images.githubusercontent.com/2692928/221404853-736a5733-7ebc-4f79-822d-cd51fecee1a6.jpeg) more details and [short video here](https://twitter.com/martinfasani/status/1628729010875166721)


Different program test now using the branch: rainmaker
The test was done after getting the pairing process done and checking how much it consumes to send a ON signal. As a difference with the other the first thing to see is WiFi activity that is represented by this 110 mA spikes about 10 times per second.

**Program built:** main/switch/rainmaker/[cloud-switch.cpp](https://github.com/martinberlin/bistable-smart-switch/blob/rainmaker/main/switch/rainmaker/cloud-switch.cpp)

![PKK-S3-Rainmaker-1000-samples-per-sec](https://user-images.githubusercontent.com/2692928/221407994-01114de6-1792-474f-8548-a929d3fe7ce3.png)









