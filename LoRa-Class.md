The `LoRa` class is the highest-level API of the library. It can only use the built-in `Packet` class to transmit and receive data. See [Error Codes](https://github.com/jgromes/LoRaLib/wiki/Error-Codes) for details on the values the functions return.

***

* ### Public member variables:
  * `float LoRa::dataRate` Data rate of the latest received packet in bits per second.
  * `int8_t LoRa::lastPacketRSSI` Received Signal Strength Indicator (RSSI) of the latest received packet in dBm.
  * `float LoRa::lastPacketSNR` Signal-to-Noise Ratio (SNR) of the latest received packet in dBm.

***

* ### Public member functions:
  * `LoRa::LoRa(Chip ch, int nss, float freq, uint32_t bw, uint8_t sf, uint8_t cr, int dio0, int dio1, uint8_t syncWord)` The default constructor.
    * `Chip ch` Type of used LoRa chip. Default value is `CH_SX1278`, other possible values are `CH_SX1272`, `CH_SX1273`, `CH_SX1276`, `CH_SX1277`, `CH_SX1278` and `CH_SX1279`.
    * `int nss` Slave Select pin of the SPI bus. On LoRenz Rev.B shield, this corresponds to the position selected on NSS header. Default value is `7`, other possible values are `6`, `5` and `4`.
    * `float freq` Frequency of the carrier wave in MHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 434.0 MHz.
    * `uint32_t bw` Bandwidth of the LoRa link in Hz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 125000, other possible values are 500000, 250000, 62500, 41700`, 31250, 20800, 15600, 10400` and 7800. Note that different chips support different bandwidths, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t sf` Spreading factor of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 9, other possible values are 12, 11, 10, 8, 7 and 6. Note that different chips support different spreading factors, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t cr` Coding rate of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 7, other possible values are 8, 6 and 5.
    * `int dio0` Digital I/O pin DIO0 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 2.
    * `int dio1` Digital I/O pin DIO1 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 3.
    * `uint8_t syncWord` LoRa sync word. Can be used to distinguish different networks. Default value is 0x12, value 0x34 is used for LoRaWAN networks.

***

  * `uint8_t LoRa::begin(uint16_t addrEeprom)` The default initialization function.
    * `uint16_t addrEeprom` Beginning of Arduino EEPROM address range where the LoRa node address will be stored. Default value is `0`. Node address is 8 bytes long, so 8 consecutive bytes in Arduino EEPROM will be used. One more byte after the end of address storage space is used to store flag that address was sucessfully generated.

***

  * `uint8_t LoRa::transmit(Packet& pack)` Function to transmit single packet.
    * `Packet& pack` Packet to be transmitted. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

***

  * `uint8_t LoRa::receive(Packet& pack)` Function to receive single packet.
    * `Packet& pack` Packet that will be used to save the received data. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

***

  * `uint8_t LoRa::sleep(void)` Function to set the LoRa module to sleep, reducing power consumption.

***

  * `uint8_t LoRa::standby(void)` Function to set the LoRa module to stand-by. It is not necessary to call this function before transmitting or receiving data, as the module will be woken up by the library automatically.

***

  * `uint8_t LoRa::setBandwidth(uint32_t bw)` Function to manually set bandwidth.
    * `uint32_t bw` Bandwidth to be set (in Hz).

***

  * `uint8_t LoRa::setSpreadingFactor(uint8_t sf)` Function to manually set spreading factor.
    * `uint8_t sf` Spreading factor to be set.

***

  * `uint8_t LoRa::setCodingRate(uint8_t cr)` Function to manually set coding rate.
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