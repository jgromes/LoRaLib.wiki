As of LoRaLib v2.0.0, the `LoRa` class only exists as an alias for the class `Module` in the standard constructor. The following two constructors are therefore equally valid.
```c++
SX1278 lora = new LoRa;
SX1278 lora = new Module;
```
This page is called "LoRa" merely for convenience sake. Most of the methods described below are implemented in class `SX127x`, which serves as base for all derived classes (`SX1278`, `SX1272` etc.). Some of the methods are also implemented/overridden in the derived classes.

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
    * `int cs` Chip Select pin of the SPI bus. On LoRenz Rev.B shield, this corresponds to the position selected on NSS header. Can be set to any Arduino digital pin. Default value is 4 on ESP32 boards and 10 on any other board.
    * `int dio0` Digital I/O pin DIO0 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 2.
    * `int dio1` Digital I/O pin DIO1 of the LoRa module. Used to fetch status of the LoRa module (TxDone and RxTimeout). Can be set to any Arduino digital pin. Default value is 3.

***

  * `int16_t begin(float freq, float bw, uint8_t sf, uint8_t cr, uint8_t syncWord, int8_t power, uint8_t currentLimit, uint16_t preambleLength, uint8_t gain)` The initialization method.
    * `float freq` Frequency of the carrier wave in MHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 434.0 MHz for SX1276/77/78/79 and 915.0 MHz for SX1272/73.
    * `float bw` Bandwidth of the LoRa link in kHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 125.0, other possible values are 500.0, 250.0, 62.5, 41.7`, 31.25, 20.8, 15.6, 10.4 and 7.8. Note that different chips support different bandwidths, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t sf` Spreading factor of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 9, other possible values are 12, 11, 10, 8, 7 and 6. Note that different chips support different spreading factors, see [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
    * `uint8_t cr` Denominator of coding rate of the LoRa link. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 7, other possible values are 8, 6 and 5.
    * `uint8_t syncWord` LoRa sync word. Can be used to distinguish different networks. Default value is 0x12, value 0x34 is used for LoRaWAN networks.
    * `int8_t power` Power output during transmission in dBm. Default value is 17, can be set to any integer in range 2 to 17 dBm.
    * `uint8_t currentLimit` Trim value for OCP (over current protection) in mA. Default value is 100, can be set to multiplies of 5 in range 45 to 120 mA and to multiples of 10 in range 120 to 240 mA. Set to 0 to disable OCP (not recommended).
    * `uint16_t preambleLength` Length of LoRa transmission preamble in symbols. The actual preamble length is 4.25 symbols longer than the set number. Default value is 8, can be set to any integer in range 6 to 65535.
    * `uint8_t gain` Gain of receiver LNA (low-noise amplifier). Default value is 0, can be set to any integer in range 1 to 6 where 1 is the highest gain. Set to 0 to enable automatic gain control (recommended).

***

  * `int16_t transmit(uint8_t* data, size_t len)` Method to transmit single packet.
    * `uint8_t* data` Data to be transmitted, in the form of byte array up to 256 bytes long.
    * `size_t len` Length of the byte array (i.e. number of bytes to transmit).


  * `int16_t transmit(const char* str)` Overload for string-only transmission.
    * `const char* str` Data to be transmitted, in the form of C-string up to 256 characters long.


  * `int16_t transmit(String& str)` Overload for string-only transmission.
    * `String& str` Data to be transmitted, in the form of Arduino String up to 256 characters long.

***

  * `int16_t receive(uint8_t* data, size_t len)` Method to receive single packet. After packet is received (or if the method times out) the LoRa modem is put to standby mode.
    * `uint8_t* data` Byte array to save the received data.
    * `size_t len` Length of the byte array (i.e. number of bytes to receive). Has to be non-zero for all transmissions with spreading factor set to 6.

  * `int16_t receive(String& str, size_t len)` Overload for string-only packets.
    * `String& str` Arduino String to save the transmitted data.
    * `size_t len` Length of the string. Has to be non-zero for all transmissions with spreading factor set to 6. For all other spreading factor values can be left 0 (default value).

***

  * `int16_t listen()` Method to start listening on LoRa packets. Unlike  `receive()`, this method does not put the modem into standby mode after receoption and will never time out. Using this method requires interrupts. Modem will stay in this mode until user changes the mode by calling `standby()`, `sleep()`, `scanChannel()` etc.

***

  * `void onReceive(void (*func)(void))` Method to set the function that will be called when new packet is received with `listen()` method.

***

  * `int16_t readData(uint8_t* data, size_t len)` Method to read packet data when new packet is received with `listen()` method. This method must be called inside the user function provided in `onReceive()`.
    * `uint8_t* data` Byte array to save the received data.
    * `size_t len` Length of the byte array (i.e. number of bytes to receive). Has to be non-zero for all transmissions with spreading factor set to 6.

  * `int16_t readData(String& str, size_t len)` Overload for string-only packets.
    * `String& str` Arduino String to save the transmitted data.
    * `size_t len` Length of the string. Has to be non-zero for all transmissions with spreading factor set to 6. For all other spreading factor values can be left 0 (default value).

***

  * `int16_t scanChannel()` Method to perform channel activity detection (CAD). The LoRa module will scan a channel according to its current settings (carrier frequency and bandwidth) and listen for any LoRa preambles. If no preamble is detected within a timeout period, it can be assumed that no LoRa transmission is currently underway.

***

  * `int16_t sleep(void)` Method to set the LoRa module to sleep, reducing power consumption.

***

  * `int16_t standby(void)` Method to set the LoRa module to stand-by. It is not necessary to call this function before transmitting or receiving data, as the module will be woken up by the library automatically.

***

  * `int16_t setBandwidth(float bw)` Method to manually set bandwidth.
    * `float bw` Bandwidth to be set (in kHz).

***

  * `int16_t setSpreadingFactor(uint8_t sf)` Method to manually set spreading factor.
    * `uint8_t sf` Spreading factor to be set.

***

  * `int16_t setCodingRate(uint8_t cr)` Method to manually set coding rate.
    * `uint8_t cr` Coding rate to be set.

***

  * `int16_t setFrequency(float freq)` Method to manually set carrier frequency.
    * `float freq` Frequency to be set (in MHz).

***

  * `int16_t setSyncWord(uint8_t syncWord)` Method to manually set LoRa sync word.
    * `uint8_t syncWord` Sync word to be set.

***

  * `int16_t setOutputPower(int8_t power)` Method to manually set power level during transmission. Allowed values range from 2 to 17 dBm.
    * `int8_t power` Power to be set (in dBm).

***

  * `int16_t setCurrentLimit(uint8_t currentLimit)` Method to manually set current limit for over current protection at transmitter amplifier. Allowde values range from 45 to 120 mA in 5 mA steps and 120 to 240 mA in 10 mA steps.
    * `uint8_t currentLimit` Current limit to be set (in mA).

***

  * `int16_t setPreambleLength(uint16_t preambleLength)` Method to manually set preamble length. Allowed values range from 6 to 65535.
    * `uint16_t preambleLength` Preamble length to be set (in symbols).

***

  * `int16_t setGain(uint8_t gain)` Method to manually set receiver amplifier gain. Allowed values range from 0 to 6. Set to 0 to enable autmatic gain control (recommende).
    * `uint8_t gain` Gain to be set. Value 1 is maximum gain, value 6 is minimum gain.

