All methods in the library return status codes in the form of signed 16-bit integer. The following list sums up all the currently implemented return codes and shows their values, aliases and brief description.

* **0** = `ERR_NONE`  
The method executed successfully.
* **-1** = `ERR_UNKNOWN`  
There was an unexpected, unknown error. If you see this, something went incredibly wrong. Your Arduino may be possesed, contact your local excorcist to resolve this error.
* **-2** = `ERR_CHIP_NOT_FOUND`  
SX127x chip was not found during initialization. This can be caused by specifying wrong chip type in the constructor (i.e. calling SX1272 contructor for SX1278 chip) or by a fault in your wiring (incorrect slave select pin).
* **-3** = `ERR_EEPROM_NOT_INITIALIZED`  
Deprecated.
* **-4** = `ERR_PACKET_TOO_LONG`  
Packet supplied to transmission methods was longer than 256 bytes. SX127x chips can not send more than 265 bytes in a single LoRa transmission.
* **-5** = `ERR_TX_TIMEOUT`  
Timed out waiting for TxDone signal from SX127x. This error can be caused by faulty wiring (unreliable connection at DIO0).
* **-6** = `ERR_RX_TIMEOUT`  
No packet arrived with a given timeframe.
* **-7** = `ERR_CRC_MISMATCH`  
The calculated and expected CRCs of received packet do not match. This means that the packet was damged during transmission and should sent again.
* **-8** = `ERR_INVALID_BANDWIDTH`  
The supplied badwidth value is invalid for this module. See [Supported LoRa Modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
* **-9** = `ERR_INVALID_SPREADING_FACTOR`  
The supplied spreading factor value is invalid for this module. See [Supported LoRa Modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
* **-10** = `ERR_INVALID_CODING_RATE`  
The supplied coding rate value is invalid.
* **-11** = `ERR_INVALID_BIT_RANGE`  
Internal only.
* **-12** = `ERR_INVALID_FREQUENCY`  
The supplied frequency value is invalid for this module. See [Supported LoRa Modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.
* **-13** = `ERR_INVALID_OUTPUT_POWER`  
The supplied output power is invalid.
* **-14** = `PREAMBLE_DETECTED`  
LoRa preamble was detected during channel activity detection. This means that there is some LoRa device currently transmitting in your channel.
* **-15** = `CHANNEL_FREE`  
No LoRa preambles were detected during channel activity detection. Your channel is free.
* **-16** = `ERR_SPI_WRITE_FAILED`  
Real value in SPI register does not match the expected one. This can be caused by faulty SPI wiring.
* **-17** = `ERR_INVALID_CURRENT_LIMIT`  
The supplied current limit value is invalid.
* **-18** = `ERR_INVALID_PREAMBLE_LENGTH`  
The supplied preamble length is invalid.
* **-19** = `ERR_INVALID_GAIN`  
The supplied gain value is invalid.
* **-20** = `ERR_WRONG_MODEM`  
User tried to execute modem-exclusive method on a wrong modem. For example, this can happen when you try to change LoRa-only configuration when FSK modem is active.
* **-21** = `ERR_INVALID_BIT_RATE`  
The supplied bit rate value is invalid.
* **-22** = `ERR_INVALID_RX_BANDWIDTH`  
The supplied receiver bandwidth value is invalid.
* **-23** = `ERR_INVALID_FREQUENCY_DEVIATION`  
The supplied frequency deviation value is invalid.
* **-24** = `ERR_INVALID_SYNC_WORD`  
The supplied FSK sync word is invalid. The sync word is either longer than 8 bytes or contains null-bytes.