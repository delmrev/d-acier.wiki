| Opcode | Name           | Direction        | Purpose                                      |
|---------|---------------|------------------|----------------------------------------------|
| 0x42    | SteamHandshake| Client → Server  | Perform Steam-based authentication.          |
| 0x63    | AuthSuccess   | Server → Client  | Authentication completed successfully.       |
| 0x64    | CreateTunnel  | Bidirectional    | Associate a channel ID with a service tunnel.|
| 0x66    | TransferData  | Bidirectional    | Carry service-specific payload data.         |