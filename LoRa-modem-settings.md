LoRa modem has several different settings that allow user ot customize the performance. The three most important are bandwidth, spreading factor and coding rate. All of them influence the effective data rate and the maximum range. It is required that all nodes in the network use the same bandwidth and spreading factor.

**Different LoRa modules support different ranges of the following parameters!** See [Supported LoRa modules](https://github.com/jgromes/LoRaLib/wiki/Supported-LoRa-modules) for details.

**1. Bandwidth**
This setting allows you to change the bandwidth of the LoRa link. Values range for very narrow bands (7.8 kHz) up to very wide bands (500 kHz). Wider bands can achieve higher datarate, however, this comes at the expense of lower modem sensitivity and therefore shorter range.

**2. Spreading factor**
At its core, LoRa is a Chirp Spread Spectrum (CSS) modulation. The number of chirps per bit of data is determined by this setting. At the highest value (SF 12), the link has higher range and is more robust, but the data rate is lowered significantly. The lowest value (SF 6) is a special case designed for the highest possible data rate. In this mode however, the length of the packet has to be known in advance. Also, CRC check is disabled.

**3. Coding rate**
LoRa modem always performs forward error correction. The amount of these error checks is expressed by the coding rate. The lowest value (CR 4/5) results in slightly higher data rate and less robust link, the highest value (CR 4/8) provides more robust link at the expense of slightly lowering data rate.