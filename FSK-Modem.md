LoRaLib supports FSK transmissions using SX127x chips. When module is initialized using the `begin()` method, LoRa modem is activated. In contrast, to activate FSK modem, method `beginFSK()` must be used. The two modems can't be used at the same time, so whenever user calls `beginFSK()`, the LoRa modem is deactivated and FSK modem is activated. Similarly, calling `begin()` method will deactivate FSK modem and activate LoRa modem. This allows user to switch between modems at runtime.

### Data transmission

After FSK modem was activated using `beginFSK()` method, all data transmissions are routed through the appropriate modem. The following transceiver methods are supported by FSK modem:
* `transmit()`
* `receive()`
* `setDio0Action()` and `setDio1Action()`
* `startTransmit()`
* `startReceive()` and `readData()`

Please note that the method `scanChannel()` can only detect LoRa transmissions, and is therefore disabled when using FSK modem.

### Configuration

FSK modem has some settings in common with LoRa modem, so the following settings have the same effect on both modems:
* `setFrequency()`
* `setOutputPower()`
* `setCurrentLimit()`
* `getFrequencyError()`

Because of the nature of FSK modulation, FSK modem settings are very different from LoRa settings. The following FSK-only parameters are currently exposed to the user:
* `setBitRate()`
* `setFrequencyDeviation()`
* `setRxBandwidth()`
* `setSyncWord()` - this method differs from LoRa `setSyncWord()` in that it accepts array of up to 8 bytes as a sync word. LoRa modem only has a single-byte sync word.
* `setNodeAddress()`
* `setBroadcastAddress()`
* `disableAddressFiltering()`

All the other configuration methods (like `setBandwidth()`, `setSpreadingFactor()`, `setGain()` etc.) are LoRa-only and unavailable when FSK modem is used. Similarly, the FSK-only configuration methods will become unavailable when LoRa modem is active.