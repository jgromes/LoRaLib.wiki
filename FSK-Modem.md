LoRaLib supports FSK transmissions using all SX127x/RFM9x chips. When module is initialized using the `begin()` method, LoRa modem is activated. In contrast, to activate FSK modem, method `beginFSK()` must be used. The two modems can't be used at the same time, so whenever user calls `beginFSK()`, the LoRa modem is deactivated and FSK modem is activated. Similarly, calling `begin()` method will deactivate FSK modem and activate LoRa modem. This allows user to switch between modems at runtime.

### Data transmission

After FSK modem was activated using `beginFSK()` method, all data transmissions are routed through the appropriate modem. The following transceiver methods are supported by FSK modem:
* `transmit()`
* `receive()`
* `setDio0Action()` and `setDio1Action()`
* `startTransmit()`
* `startReceive()` and `readData()`

Please note that the method `scanChannel()` can only detect LoRa transmissions, and is therefore disabled when using FSK modem.

### Direct Mode

FSK modem supports direct data mode (aka "continuous mode" in the datasheet). In this mode, data are not transmitted as packets, but rather any data received as serial bits on DIO1 (data) and DIO2 (clock) will be immediately transmitted using simple FSK. While this mode doesn't offer features like CRC and address filtering that are available in packet mode, it allows direct manipulation of the FSK output. 

**Possible uses**
* Transmitting FM notes that can be received by any FM radio: https://youtu.be/a0CyXdC6qJg
* FSK RTTY (radio teletype) transmissions: https://youtu.be/I5VkxEPc2zw

**Direct mode data reception**  
To start receiving in direct mode, use the method `receiveDirect()`. Any data received by the radio will be ouput to DIO1 (data) and DIO2. It is up to the user to manage the data stream and the clock.

**Direct mode data tranmission**  
To start transmitting in direct mode, use the method `tranmsmitDirect()`. SX127x will enter direct mode and immediately start transmitting on the currently set frequency. To quickly set frequencies (e.g. when transmitting RTTY signals), use the overload `tranmsmitDirect(uint32_t freq)` where `uint32_t freq` is a 24-bit raw frequency. The output frequency will be:

_Frf [Hz] = Fstep * freq [uint32_t]_

where _Frf_ is the output carrier frequency in hertz, _Fstep_ is 61 Hz and _freq_ is the value passed to `directMode()` method. Please note that no range checks are performed when setting frequency this way, so it is the user's responsibility to make sure the frequency is in range for the particular SX127x chip!

After calling `tranmsmitDirect()`, SX127x's transmitter will be activated immediately. This can jam other devices in the same frequency band. **It is the user's responsibility to disable the transmitter when it is not needed!** You can use methods like `standby()` or `sleep()`.

While direct mode is active, SX127x is unable to receive packets. To deactivate direct mode, call the method `packetMode()`.

### Configuration

FSK modem has some settings in common with LoRa modem, so the following settings have the same effect on both modems:
* `setFrequency()`
* `setOutputPower()`
* `setCurrentLimit()`
* `getFrequencyError()`
* `setCRC()`

Because of the nature of FSK modulation, FSK modem settings are very different from LoRa settings. The following FSK-only parameters are currently exposed to the user:
* `setBitRate()`
* `setFrequencyDeviation()`
* `setRxBandwidth()`
* `setDataShaping()`
* `setSyncWord()` - this method differs from LoRa `setSyncWord()` in that it accepts array of up to 8 bytes as a sync word. LoRa modem only has a single-byte sync word.
* `setNodeAddress()`
* `setBroadcastAddress()`
* `disableAddressFiltering()`

All the other configuration methods (like `setBandwidth()`, `setSpreadingFactor()`, `setGain()` etc.) are LoRa-only and unavailable when FSK modem is used. Similarly, the FSK-only configuration methods will become unavailable when LoRa modem is active.