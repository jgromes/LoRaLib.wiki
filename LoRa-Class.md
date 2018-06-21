The `LoRa` class is the highest-level API of the library. It can only use the built-in `Packet` class to transmit and receive data. See [Error Codes](https://github.com/jgromes/LoRaLib/wiki/Error-Codes) for details on the values the functions return.

* Public member variables:
  * `float LoRa::dataRate` Data rate of the latest received packet in bits per second.
  * `int8_t LoRa::lastPacketRSSI` Received Signal Strength Indicator (RSSI) of the latest received packet in dBm.
  * `float LoRa::lastPacketSNR` Signal-to-Noise Ratio (SNR) of the latest received packet in dBm.

* Public member functions:
  * `LoRa::LoRa(Chip ch, int nss, float freq, Bandwidth bw, SpreadingFactor sf, CodingRate cr, int dio0, int dio1)` The default constructor.
    * `Chip ch` Type of used LoRa chip. Default value is `CH_SX1278`, other possible values are `CH_SX1272`, `CH_SX1273`, `CH_SX1276`, `CH_SX1277`, `CH_SX1278` and `CH_SX1279`.
    * `int nss` Slave Select pin of the SPI bus. On LoRenz Rev.B shield, this corresponds to the position selected on NSS header. Default value is `7`, other possible values are `6`, `5` and `4`.
    * `float freq` Frequency of the carrier wave in MHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 434.0 MHz.
    * `Bandwidth  bw` Bandwidth of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is `BW_125_00_KHZ`, other possible values are `BW_500_00_KHZ`, `BW_250_00_KHZ`, `BW_62_50_KHZ`, `BW_41_70_KHZ`, `BW_31_25_KHZ`, `BW_20_80_KHZ`, `BW_15_60_KHZ`, `BW_10_40_KHZ` and `BW_7_80_KHZ`. Note that SX1272 and SX1273 chips only support values `BW_500_00_KHZ`, `BW_250_00_KHZ` and `BW_125_00_KHZ`.
    * `SpreadingFactor sf` Spreading factor of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is `SF_9`, other possible values are `SF_12`, `SF_11`, `SF_10`, `SF_8`, `SF_7` and `SF_6`.
    * `CodingRate cr` Coding rate of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is `CR_4_7`, other possible values are `CR_4_8`, `CR_4_6` and `CR_4_5`.
    * `int dio0` Digital I/O pin DIO0 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 2.
    * `int dio1` Digital I/O pin DIO1 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 3.

  * `uint8_t LoRa::begin(uint16_t addrEeprom)` The default initialization function.
    * `uint16_t addrEeprom` Beginning of Arduino EEPROM address range where the LoRa node address will be stored. Default value is `0`. Node address is 8 bytes long, so 8 consecutive bytes in Arduino EEPROM will be used. One more byte after the end of address storage space is used to store flag that address was sucessfully generated.

  * `uint8_t LoRa::transmit(Packet& pack)` Function to transmit single packet.
    * `Packet& pack` Packet to be transmitted. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

  * `uint8_t LoRa::receive(Packet& pack)` Function to receive single packet.
    * `Packet& pack` Packet that will be used to save the received data. See [Packet Class](https://github.com/jgromes/LoRaLib/wiki/Packet-Class) and [Basics](https://github.com/jgromes/LoRaLib/wiki/Basics) for details on packets.

  * `uint8_t LoRa::sleep(void)` Function to set the LoRa module to sleep, reducing power consumption.

  * `uint8_t LoRa::standby(void)` Function to set the LoRa module to stand-by. It is not necessary to call this function before transmitting or receiving data, as the module will be woken up by the library automatically.

  * `uint8_t LoRa::setBandwidth(Bandwidth bw)` Function to manually set bandwidth.
    * `Bandwidth bw` Bandwidth to be set.

  * `uint8_t LoRa::setSpreadingFactor(SpreadingFactor sf)` Function to manually set spreading factor.
    * `SpreadingFactor sf` Spreading factor to be set.

  * `uint8_t LoRa::setCodingRate(CodingRate cr)` Function to manually set coding rate.
    * `CodingRate cr` Coding rate to be set.

  * `uint8_t LoRa::setFrequency(float freq)` Function to manually set carrier frequency.
    * `float freq` Frequency to be set.