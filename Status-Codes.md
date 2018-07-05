All functions in the library return these constants as a feedback to the higher-level system.

***
__Generic/startup codes:__

* `ERR_NONE`  
Function executed successfully.
* `ERR_CHIP_NOT_FOUND`  
The selected chip was not found. This could be due to a fault in the wiring or incorrect `nss` pin selection.
* `ERR_EEPROM_NOT_INITIALIZED`  
Only on ESP32. The EEPROM failed to initialize during library startup.

***
__Transmission codes:__

* `ERR_PACKET_TOO_LONG`  
Packet that the user is trying to transmit is longer than 256 bytes (including source and destination addresses).
* `ERR_TX_TIMEOUT`  
Timeout occured while transmitting packet. This should not happen, if you see this error, check your wiring.

***
__Reception codes:__

* `ERR_RX_TIMEOUT`  
Timeout occured while receiver was waiting for valid LoRa transmission.
* `ERR_CRC_MISMATCH`  
The received packet was corrupted during transfer and was discarded (calculated and expected CRCs do not match).

***
__Channel activity detection:__

* `CHANNEL_FREE`  
No LoRa signal was detected.
* `PREAMBLE_DETECTED`  
Detected valid LoRa preamble.

***
__Settings-related codes:__

* `ERR_INVALID_BANDWIDTH`  
The supplied bandwidth is not supported by the selected chip, or is invalid.
* `ERR_INVALID_SPREADING_FACTOR`  
The supplied spreading factor is not supported by the selected chip, or is invalid.
* `ERR_INVALID_CODING_RATE`  
The supplied coding rate is not supported by the selected chip, or is invalid.
* `ERR_INVALID_FREQUENCY`  
The supplied frequency is not supported by the selected chip, or is invalid.
* `ERR_INVALID_OUTPUT_POWER`  
The supplied output power is not supported by the selected chip, or is invalid.

***
__Internal-only:__

* `ERR_INVALID_BIT_RANGE`  
Bit range provided to `Module::getRegValue()` or `Module::setRegValue()` is invalid.


