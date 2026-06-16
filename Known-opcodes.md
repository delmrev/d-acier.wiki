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
| Opcode | Name           |PayloadType|Purpose                                      |
|:-------|:---------------|:----------|:---------------------------------------------|
|0x31, 0x32, 0x33, 0x34|STATISTICS_RESULT | Bidirectional |Send all stats |
|0x35|WRITE_STATISTICS_RESULT | ToClient |Send stats state |
|0x42|AUTOMATCH_SESSION_START|  Bidirectional| |
|0x43|AUTOMATCH_CREATED|  Bidirectional | |
|0x45|AUTOMATCH_CANCEL|  Bidirectional | |
|0xE1|CONNECTION_INFO_MSG|  Bidirectional | Provide p2p connection info, has 3 type|
|0xE2|SystemMessage|  Bidirectional | |
|0xE4|FRIEND_MESSAGE|  ToClient | |
|0xE8|BROWSING_MESSAGE|  Bidirectional | |
|0xE9|LOBBY_MESSAGE|  Bidirectional | |
|0xEA|LOBBY_INFO_MESSAGE|  Bidirectional | |
|0xEB|LOBBY_PRIVATE_MSG|  Bidirectional | |
|0xEB|GENERAL_INFO|  ToClient | |
|0xEC|INVITE_RESPONSE|  ToClient | |
|0xEE|BROWSE_MESSAGE_END|  ToClient | |
|0xEF|BROWSE_MESSAGE|  Bidirectional | |
|0xF1|GENERAL_INFO/LOBBY_MSG| Bidirectional | |
|0xF4|SYSTEM_MESSAGE|  ToClient | |
|0xC1|CONTINUE| Bidirectional | Has 1 byte StatusCode |
|0xC5|FRIEND_PRESENCE| Relay/ToServer |  |
|0xC5|TEAM_COMMAND| ToClient |  |
|0xCA|CHAT_JOIN| Bidirectional |  |
|0xCC|CHAT_LEAVE| Bidirectional |  |
|0xCD|CHAT_MESSAGE| Bidirectional |  |
|0xCE|CHANNEL_CHAT_NBROOMS| Bidirectional |  |
|0xCF|CHAT_ROOM_INFO| ToClient |  |
|0xCF|ADD_EXTERNAL_API_FRIEND| Bidirectional |  |
