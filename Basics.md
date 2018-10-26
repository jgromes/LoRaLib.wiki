The purpose if this page is to show the basic usage of the library API.

1. First of all, you need to have SX127x or RFM9x module wired correctly to your Arduino. This includes connecting the SPI bus, as well as at least the DIO0 pin. It is also highly recommended to connect DIO1 pin, since this provides access to some additional features (e.g. channel activity detection).

2. After everything is wired together, you have to provide the pin configuration to the library. This is done in the library object contructor, for example `SX1278 lora = new LoRa(7, 2, 3);` will create LoRa object for SX1278 module with SPI slave select pin connected to Arduino digital pin 7, DIO0 connected to Arduino D2 and DIO1 to Arduino D3. If you have a different LoRa module supported by LoRaLib, just change the type, e.g. `SX1272 lora2 = new LoRa(7, 4, 5);`*

3. After the object is created, the LoRa module has to be initialized using the `begin()` method. Typically, this is done in Arduino `setup()` function. If you want to change the module settings (LoRa modulation parameters, output power, current limit etc.), this can be done by providing appropriate values to the `begin()` method. See [Settings example](https://github.com/jgromes/LoRaLib/blob/master/examples/Settings/Settings.ino) for details.

4. At this point, your LoRa module is ready to `transmit()` or `receive()`any data you want! See the examples for details on how to use all the library features, including:
   * channel activity detection
   * interrupt-driven transmission/reception
   * runtime configuration changes
   * FSK modem

*Currently supported modules are the SX127x series (SX1272/73/76/77/78/79) and RFM9x series (RFM95/96/97/98). Multiple LoRa objects can be created, as long as the platform provides enough RAM and the pins (SPI slave select, DIO0, DIO1) do not conflict.