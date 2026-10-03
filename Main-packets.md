## Packet 0x63
This packet establishes a connection with the client, reports the authorisation status and is sent only by the server;
Payload Format: QQIBs;
### Example confirm:
``` 
0000   63 00 00 00 00 00 00 00 01 00 00 00 00 00
0010   00 00 00 00 00 00 3c 00 00 00 00 00 00 00 00 00
```
Where:
- byte opcode
- 8 bytes - int64 user id
- 8 bytes - int64 unknown
- 4 bytes - int32 unknown value 60 (static)
- byte Status Code 0x00 (Confirm)
- unk bytes
### Example not registered: 
```
0000   63 FF FF FF FF FF FF FF FF 00 00 00 00 00
0010   00 00 00 00 00 00 3c 1d 00 00 00 00 00 00 00 00
```
- int64 userid replased to ```-1```
- byte StatusCode choosed to ```UnknownExternalApiAccount (0x1d)```
## Packet 0x64
This package opens channels so that the client can communicate via them
The packet comes in two formats, client and server, but follows the structure of the base packet
```
struct BasePacket {
    uint8 opcode;
    uint32 tunnelId;
    uint8[] data;
}
```
### Example client:
```
struct ClientdPacket {
    uint8 opcode;
    uint32 tunnelIdRequested;
    string command;
}
```
```
0000   64 00 00 00 01 00 00 00 03 6d 6d 73         ..d........mms

```
Where the data is in the format `S`; in this case, the command is `mms`
### Example server response:
```
struct ServerdPacket {
    uint8 opcode;
    uint32 tunnelId;
    uint32 ConfirmTunnelId;
}
```
```
0000   64 00 00 00 01 00 00 00 01
```
The server sends a message in the `I` format, which confirms that the channel has been opened; the number under which the channel will be opened is selected from `tunnelIdRequested` 
> [!IMPORTANT]
> For the `mms` command, the server always returns channel 1 
## Packet 0x66
This packet carries any specific data and is the main packet in the protocol; the header is the same for both the server and the client.
``` 
struct DataPacket {
    uint8 opcode;
    uint32 tunnelId;
    uint16 payloadLength
    uint8 payloadOpcode
    uint8[] payload
}
```
### Example:
```
0000   66 00 00 00 02 00 02 c1 00
```
## Packet 0x67
This packet closes the channels previously opened by packet 0x64; the packet may be sent by either the server or the client
```
struct ClientdPacket {
    uint8 opcode;
    uint32 tunnelIdCloses;
}
```
## Example:
```
0000   67 00 00 00 02
```
> [!IMPORTANT]
> If a client closes the `mms` channel, the server closes the remaining channels automatically by sending the relevant packets