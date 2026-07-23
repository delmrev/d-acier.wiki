Data types in this wiki are defined by the data types specified by the game developer. All data is written using the “key char” format, for example: “BBHLLQ”. All writed as big endian

| char | definition |
| :---: | :--- |
| B/b | uint8 |
| H | uint16 |
| I/L | int32 |
| Q | int64 |
| R | uint64 |
| S/s | uint32 length + string UTF-8 bytes |
| #c | uint16 length + string UTF-8 bytes |
| #v | bytes array, const length |
| a | bool |
| f | float |
| d | double |

##  Status Code
The status code is a uint8 (B) 
| byte | definition |
| :---: | :--- |
| 0x0 | Success |
| 0x1 | Refused |
| 0x2 | ConnectionLost |
| 0x3 | NotAvailable |
| 0x4 | Timeout |
| 0x5 | Full |
| 0x6 | PendingClientListFull |
| 0x7 | AlreadyInSession |
| 0x8 | InvalidUserName |
| 0x9 | InvalidSessionInfo |
| 0xA | IdReclaimed |
| 0xB | IncorrectIdentification |
| 0xC | IncorrectVersion |
| 0xD | DatabaseError |
| 0xF | UserDisconnectRequest |
| 0x10 | Kicked |
| 0x11 | AutoMatchNumPlayersChanged |
| 0x12 | InvalidTicket |
| 0x13 | NotAllowedToPlayThisGame |
| 0x14 | Failed |
| 0x15 | KickedAtEndGame |
| 0x16 | KickedDueToBadPerformance |
| 0x17 | BannedFromMultiplayer |
| 0x18 | BannedFromDedicatedServer |
| 0x19 | DedicatedServerRequiresPassword |
| 0x1A | DedicatedServerInvalidPassword |
| 0x1B | BannedFromSession |
| 0x1C | VacCheckFailed |
| 0x1D | UnknownExternalApiAccount |
| 0x1E | NoDedicatedServerAvailable |
| 0x1F | CannotJoinWhilePlaying |