This page describes methods exclusive to the FSK modem. This is not a complete list of methods supported by this modem, as some of them are shared with LoRa modem. See [FSK Modem](https://github.com/jgromes/LoRaLib/wiki/FSK-Modem) for details.

***

### Public member methods

***

  * `int16_t beginFSK(float freq, float br, float freqDev, float rxBw, int8_t power, uint8_t currentLimit, falot sh)` The FSK modem initialization method.
    * `float freq` Frequency of the carrier wave in MHz. See [Lora modem settings](https://github.com/jgromes/LoRaLib/wiki/LoRa-modem-settings) for details. Default value is 434.0 MHz for SX1276/77/78/79 and 915.0 MHz for SX1272/73.
    * `float br` Bit rate of the FSK transmission in kbps (kilobits per second). Default value is 48.0, possible values are in range 1.2 to 300.0 kbps.
    * `float freqDev` Frequency deviation of the FSK transmission in kHz. Default value is 50.0 kHz, possible values are in range 0.6 to 200.0 kHz. Please note that the allowed range changes based on bit rate setting, so that the following condition is always met: `FreqDev + BitRate/2 <= 250 kHz`.
    * `float rxBw` Receiver bandwidth in kHz. Default value is 125.0 kHz, other possible values are 2.6, 3.1, 3.9, 5.2, 6.3, 7.8, 10.4, 12.5, 15.6, 20.8, 25.0, 31.3, 41.7, 50.0, 62.5, 83.3, 100.0, 166.7, 200.0 and 250.0 kHz.
    * `int8_t power` Power output during transmission in dBm. Default value is 17, can be set to any integer in range 2 to 17 dBm.
    * `uint8_t currentLimit` Trim value for OCP (over current protection) in mA. Default value is 100, can be set to multiplies of 5 in range 45 to 120 mA and to multiples of 10 in range 120 to 240 mA. Set to 0 to disable OCP (not recommended).
    * `float sh` Gaussian shaping bandwidth-time product that will be used for data shaping. Default value is 0.3, other possible values are 0.5 or 1.0. Set to 0.0 to disable data shaping.

***

 * `int16_t setBitRate(float br)` Method to manually set bit rate.
    * `float br` Bit rate to be set (in kbps).

***

 * `int16_t setFrequencyDeviation(float freqDev)` Method to manually set frequency deviation.
    * `float freqDev` Frequency deviation to be set (in kHz).

***

 * `int16_t setRxBandwidth(float rxBw)` Method to manually set receiver bandwidth.
    * `float rxBw` Receiver bandwidth to be set (in kHz).

***

 * `int16_t setDataShaping(float sh)` Method to manually set data shaping.
    * `float sh` Gaussian shaping bandwidth-time product that will be used for data shaping. Allowed values are 0.3, 0.5 or 1.0. Set to 0.0 to disable data shaping.

***

 * `int16_t setSyncWord(uint8_t* syncWord, size_t len)` Method to manually set FSK sync word. The default sync word is `0x2D01`.
    * `uint8_t* syncWord` Sync word as byte array of up to 8 bytes. Sync words that contain values `0x00` are considered inavlid.
    * `size_t len` Sync word length in bytes. Sync words longer than 8 bytes are considered invalid.

***

 * `int16_t setNodeAddress(uint8_t nodeAddr)` Method to manually set node address. Calling this method will enable address filtering (disabled by default). Any received packets that do not contain the address of this node will be discarted.
    * `uint8_t nodeAddr` Node address to be set.

***

 * `int16_t setBroadcastAddress(uint8_t broadAddr)` Method to manually set broadcast address. Calling this method will enable address filtering (disabled by default). Any received packets that do not contain the address of this node or the broadcast address will be discarted.
    * `uint8_t broadAddr` Broadcast address to be set.

***

 * `int16_t disableAddressFiltering()` Method to manually disable address filtering. Calling this method will also erase previously set node and broadcast addresses