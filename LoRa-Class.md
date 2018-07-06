As of LoRaLib v2.0.0, the `LoRa` class only exists as an alias for the class `Module` in the standard constructor. The following two constructors are therefore equally valid.
```
SX1278 lora = new LoRa;
SX1278 lora = new Module;
```
This page is called "LoRa Class" merely for convenience sake. Most of the methods described below are implemented in class `SX127x`, which serves as base for all derived classes (`SX1278`, `SX1272` etc.). Some of the methods are also implemented/overriden in the derived classes.

See [Error Codes](https://github.com/jgromes/LoRaLib/wiki/Error-Codes) for details on the values the methods return.

***

### Public member variables

***
  * `float dataRate` Measured data rate of the latest received packet in bits per second.
  * `int8_t lastPacketRSSI` Received Signal Strength Indicator (RSSI) of the latest received packet in dBm.
  * `float lastPacketSNR` Signal-to-Noise Ratio (SNR) of the latest received packet in dBm.

***

### Public member functions

***
  * `LoRa(int cs, int int0, int int1)` The default constructor.
    * `int cs` Chip Select pin of the SPI bus. On LoRenz Rev.B shield, this corresponds to the position selected on NSS header. Can be set to any Arduino digital pin. Default value is 7.
    * `int dio0` Digital I/O pin DIO0 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 2.
    * `int dio1` Digital I/O pin DIO1 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 3.

***

  * `uint8_t begin(float freq, float bw, uint8_t sf, uint8_t cr, uint8_t syncWord, int8_t power, uint16_t addrEeprom)` The default initialization function.
    * `float freq` Frequency of the carrier wave in MHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 434.0 MHz.
    * `float bw` Bandwidth of the LoRa link in kHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 125.0, other possible values are 500.0, 250.0, 62.5, 41.7`, 31.25, 20.8, 15.6, 10.4 and 7.8. Note that different chips support different bandwidths, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t sf` Spreading factor of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 9, other possible values are 12, 11, 10, 8, 7 and 6. Note that different chips support different spreading factors, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t cr` Denominator of coding rate of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 7, other possible values are 8, 6 and 5.
    * `uint8_t syncWord` LoRa sync word. Can be used to distinguish different networks. Default value is 0x12, value 0x34 is used for LoRaWAN networks.
    * `int8_t power` Power output during transmission in dBm. Default value is 17, can be set to any integer in range 2 to 17 dBm.
    * `uint16_t addrEeprom` Beginning of Arduino EEPROM address range where the LoRa node address will be stored. Default value is `0`. Node address is 8 bytes long, so 8 consecutive bytes in Arduino EEPROM will be used. One more byte after the end of address storage space is used to store flag that address was sucessfully generated.

***

  * `uint8_t transmit(Packet& pack)` Function to transmit single packet.
    * `Packet& pack` Packet to be transmitted. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

***

  * `uint8_t receive(Packet& pack)` Function to receive single packet.
    * `Packet& pack` Packet that will be used to save the received data. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

***

  * `uint8_t scanChannel()` Function to perform channel activity detection (CAD). The LoRa module will scan a channel according to its current settings (carrier frequency and bandwidth) and listen for any LoRa preambles. If no preamble is detected within a timeout period, it can be assumed that no LoRa transmission is currently underway.

***

  * `uint8_t sleep(void)` Function to set the LoRa module to sleep, reducing power consumption.

***

  * `uint8_t standby(void)` Function to set the LoRa module to stand-by. It is not necessary to call this function before transmitting or receiving data, as the module will be woken up by the library automatically.

***

  * `uint8_t setBandwidth(float bw)` Function to manually set bandwidth.
    * `float bw` Bandwidth to be set (in kHz).

***

  * `uint8_t setSpreadingFactor(uint8_t sf)` Function to manually set spreading factor.
    * `uint8_t sf` Spreading factor to be set.

***

  * `uint8_t setCodingRate(uint8_t cr)` Function to manually set coding rate.
    * `uint8_t cr` Coding rate to be set.

***

  * `uint8_t LoRa::setFrequency(float freq)` Function to manually set carrier frequency.
    * `float freq` Frequency to be set (in MHz).

***

  * `uint8_t LoRa::setSyncWord(uint8_t syncWord)` Function to manually set LoRa sync word.
    * `uint8_t syncWord` Sync word to be set.

***

  * `uint8_t LoRa::setOutputPower(int8_t power)` Function to manually set power level during transmission. Allowed values range from 2 to 17 dBm.
    * `int8_t power` Power to be set (in dBm).