LoRaLib contains support for a simple addressing system. During initialization (in the begin method), the library randomly generates 8-byte address. This is the node address that will be used when transmitting packets from this Arduino. The address is only generated once (when the library is initialized for the first time) and stored in Arduino EEPROM.

The addresses of source and destination nodes are a mandatory part of LoRaLib `Packet` - it is not possible to transmit a LoRaLib packet without source and/or destination address.

When a new instance of `Packet` class is created, user can omit filling in the source address. For example, the following packet will contain destination address "01:23:45:67:89:AB:CD:EF", the string "Hello World!" and source address of the node that created it (added automatically).

`Packet pack("01:23:45:67:89:AB:CD:EF", "Hello World!");`

Methods for manipulating and accessing the addresses are a part of the `Packet` class. The addresses in a packet can be accessed as C-strings with added colons between the address bytes, or as byte arrays. Packet address can be therefore set in two ways:

`pack.setDestinationStr("01:23:45:67:89:AB:CD:EF");`

or by accessing each byte of the address:

```
for(int i = 0; i < 8; i++) {
  pack.source[i] = i;
}
```

### Packet filtering
**LoRaLib does not filter incoming packets - this is left up to the user!** In other words, LoRaLib will always be able to receive any LoRa transmission (as long as LoRa modem settings of the transmitter matches the receiver).

### Non-default LoRa node address location in EEPROM
The default location in EEPROM is the first 9 bytes (address 0 to 8), where the first 8 bytes store the address and the 9th byte serves as a flag to prevent LoRaLib from overwriting the node address. The default EEPROM location can be changed in order to avoid conflict with user application by providing the first EEPROM byte to the begin method, for example:

```
LoRa lora;

void setup() {
  lora.begin(200);
}
```

This will set the LoRa node address location to EEPROM bytes 200 to 208.