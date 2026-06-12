# Eugnet

The protocol runs over TCP. All communication is encrypted using TLS 1.3.

Packets are framed using a 16-bit unsigned length prefix (`uint16`)
containing the payload size in bytes.

All multi-byte integer fields are encoded in big-endian order.

Base packet structure:

```c
struct BasePacket {
    uint8 opcode;
    uint32 channelId;
}
```

### Channel ID

`channelId` is a client-assigned logical tunnel identifier.

The server does not assign channel IDs. Instead, the client selects a free
`channelId` and binds it to a service by sending a `CreateTunnel` packet.

Example:

- `channelId = 1`, service name = `"mms"`
- `channelId = 2`, service name = `"friend"`

After a successful bind, all `TransferData` packets using that `channelId`
are routed to the corresponding service.

`channelId` is not equivalent to a service ID. The same service may use
different channel IDs after reconnecting. Clients appear to increment the
channel ID after reconnects instead of reusing the old value.

Channel 0 is named as `Greetings`