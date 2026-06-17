# Eugnet

The protocol runs over TCP. All communication is encrypted using TLS 1.3.

Packets are framed using a 16-bit unsigned length prefix (`uint16`)
containing the payload size in bytes.

All multi-byte integer fields are encoded in big-endian order.

Base packet structure:

```c
struct BasePacket {
    uint8 opcode;
    uint32 tunnelId;
    byte[] data;
}
```

### Tunnel ID

`tunnelId` is a client-assigned logical tunnel identifier.

The server does not assign channel IDs. Instead, the client selects a free
`tunnelId` and binds it to a service by sending a `CreateTunnel` packet.

Example:

- `tunnelId = 1`, service name = `"mms"`
- `tunnelId = 2`, service name = `"friend"`

After a successful bind, all `TransferData` packets using that `tunnelId`
are routed to the corresponding service.

`tunnelId` is not equivalent to a service ID. The same service may use
different channel IDs after reconnecting. Clients appear to increment the
channel ID after reconnects instead of reusing the old value.

Tunnel 0 is named as `Greetings` and is used to authenticate clients