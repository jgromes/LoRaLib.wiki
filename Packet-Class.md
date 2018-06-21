The `Packet` class is used to store the received and/or transmitted data.

* Public member variables:
  * `uint8_t Packet::source[8]` 8-byte address of the source LoRa node.
  * `uint8_t Packet::destination[8]` 8-byte address of the destination LoRa node.
  * `char Packet::data[240]` A null-terminated string of up to 240 characters. This limit is required due to the limitations of SX127x internal FIFO buffer, which can only hold 256 bytes of data. Since 8 bytes are used for the packet source and another 8 for destination, 240 bytes are left for the actual data.
  * `uint8_t Packet::length` Length of tha packet in bytes, including the `source` and `destination` addresses.

* Public member functions:
  * `Packet::Packet(void)` The default constructor. The constructed packet source address will be the address of the node which constructed it, destination will be "00:00:00:00:00:00:00:00" and data will be empty.

  * `Packet::Packet(const char dest[24], const char dat[240])` An overloaded constructor for creating packets with given destination address and data. The constructed packet will have the source of the node which constructed it.
    * `const char dest[24]` Destination address in the form of address string.
    * `const char dat[240]` Data in the form of null-terminated string.

  * `Packet::Packet(uint8_t dest[8], const char dat[240])` An overloaded constructor for creating packets with given destination address and data. The constructed packet will have the source of the node which constructed it.
    * `uint8_t dest[8]` Destination address in the form of 8-byte array.
    * `const char dat[240]` Data in the form of null-terminated string.

  * `Packet::Packet(const char src[24], const char dest[24], const char dat[240])` An overloaded constructor for creating packets with given destination address, source address and data.
    * `const char src[24]` Source address in the form of address string.
    * `const char dest[24]` Destination address in the form of address string.
    * `const char dat[240]` Data in the form of null-terminated string.

  * `Packet::Packet(uint8_t  src[24], uint8_t  dest[24], const char dat[240])` An overloaded constructor for creating packets with given destination address, source address and data.
    * `uint8_t  src[8]` Source address in the form of 8-byte array.
    * `uint8_t  dest[8]` Destination address in the form of 8-byte array.
    * `const char dat[240]` Data in the form of null-terminated string.

  * `void Packet::getSourceStr(char src[24])` Function to get the source address in the form of address string.
    * `char src[24]` Buffer to store the address string.

  * `void Packet::getDestinationStr(char dest[24])` Function to get the destination address in the form of address string.
    * `char dest[24]` Buffer to store the address string.

  * `void Packet::setSourceStr(const char src[24])` Function to set the source address in the form of address string.
    * `const char src[24]` The address string.

  * `void Packet::setDestinationStr(const char dest[24])` Function to set the destination address in the form of address string.
    * `const char dest[24]` The address string.

  * `void Packet::copyInto(Packet& pack)` Function to copy contents of this packet into a different one. Both addresses and data will be copied.
    * `Packet& pack` The empty packet which will be filled with address and data of the original one.

  * `void Packet::setPacketData(char charArray[240])` Function to change data of a packet.
    * `char charArray[240]` Data to be set in the form of C-string.

  * `void Packet::setPacketData(String str)` Function to change data of a packet.
    * `String str` Data to be set in the form of Arduino String.

  * `void Packet::setPacketData(float f, uint8_t decimals)` Function to change data of a packet.
    * `float f` Data to be set in the form of floating-point number.
    * `uint8_t decimals` Number of decimal points (default: 3).