| Opcode | Alias | Name           | Direction        | Purpose                                      |
|:-------|:------|:---------------|:-----------------|:---------------------------------------------|
| 0x41 |  | Login | Client → Server | Perform Steam-based authentication, but uses in Wargame |
| 0x42   |  | SteamHandshake| Client → Server  | Perform Steam-based authentication.          |
| 0x63   | c | AuthSuccess   | Server → Client  | Authentication completed successfully.       |
| 0x64   | d | CreateTunnel  | Bidirectional    | Associate a channel ID with a service tunnel.|
| 0x65 | e | unk | Server → Client |
| 0x66   | f | TransferData  | Bidirectional    | Carry service-specific payload data.         |
| 0x67   | g | CloseTunnel   | Bidirectional    | Close Tunnel |
| 0x7A   |  | EmergencyDisconnect| Client → Server | Emergency disconnect when the game does not provide for such a disconnect (crash) |

F opcodes:
| Opcode | Name           |PayloadType|Type| Purpose                                      |
|:-------|:---------------|:----------|:---|:---------------------------------------------|
|0x31, 0x32, 0x33, 0x34|STATISTICS_RESULT | QQsQQLL+n*#vs | ToClient |Send all stats |
|0x35|WRITE_STATISTICS_RESULT | aa | ToClient |Send stats state |
|0x42|AUTOMATCH_SESSION_START| BBHLLQ | ToClient| |
|0x43|AUTOMATCH_CREATED| aQaLBBBs | ToClient | |
|0x43|AUTOMATCH_CREATED| aQaLBBBs | ToClient | |
|0x43|AUTOMATCH_CREATED| aQaLBBBs | ToClient | |
|0x43|AUTOMATCH_CREATED| aQaLBBBs | ToClient | |

