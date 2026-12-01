# Xbox 360 message-symbol inventory

## Provenance

This inventory is transcribed from the string-extraction output supplied for the original Dark Souls II Xbox 360 executable (Title ID 465307E4). The output contains the source-path string `N:\\FRPG2SV\\src\\Game\\Common\\src\\Frpg2RequestMessage.pb.cc` and fully qualified symbols under `Frpg2RequestMessage`.

This is evidence that the executable contains protobuf-generated message classes or descriptors with these names. It is **not** a recovered `.proto` schema, a packet capture, or proof of the exact wire format used by a live Xbox 360 session.

## Message families present in the extraction

### Login/bootstrap
- `RequestQueryLoginServerInfo` / `RequestQueryLoginServerInfoResponse`
- `RequestHandshake` / `RequestHandshakeResponse`
- `GetServiceStatus` / `GetServiceStatusResponse`
- `RequestWaitForUserLogin` / `RequestWaitForUserLoginResponse`
- `RequestCheckLogin` / `RequestCheckLoginResponse`
- `RequestGetLoginPlayerCharacter` / `RequestGetLoginPlayerCharacterResponse`
- `RequestUpdateLoginPlayerCharacter` / `RequestUpdateLoginPlayerCharacterResponse`
- `UserLoginInfo`, `LoginClientInfo`, `DateTime`, `SocketOptionSetting`

### Login/session lifecycle
- `RequestNotifyJoinSession` / `RequestNotifyJoinSessionResponse`
- `RequestNotifyLeaveSession` / `RequestNotifyLeaveSessionResponse`
- `RequestNotifyDisconnectSession` / `RequestNotifyDisconnectSessionResponse`
- `UserLogout`, `ServerPing`

### Game-server assignment and push
- `RequestGetPlayerConnectGameServer` / `RequestGetPlayerConnectGameServerResponse`
- `PlayerConnectServerInfo`, `GetConnectGameServerPortIdResponse`
- `NotifyClientServerInfoToPushServer`, `PushLoginUserInfo`
- `NotifyLoginToPushServer`, `NotifyLogoutToPushServer`
- `RequestSendMessageToPushClient`, `PushRequestHeader`

### Asynchronous world data
- `RequestCreateBloodstain`
- `RequestGetBloodstainList` / `RequestGetBloodstainListResponse`
- `BloodstainInfo`, `CellLimitData`
- `RequestGetDeadingGhost` / `RequestGetDeadingGhostResponse`
- A second extracted symbol group also contains `RequestCreateGhostData`, `RequestCreateGhostDataResponse`, `RequestGetGhostDataList`, `GhostData`, and `RequestGetGhostDataListResponse`.

### Signs and summon coordination
- `RequestCreateSign` / `RequestCreateSignResponse`
- `RequestUpdateSign` / `RequestUpdateSignResponse`
- `RequestRemoveSign` / `RequestRemoveSignResponse`
- `RequestGetSignList` / `RequestGetSignListResponse`
- `RequestSummonSign` / `RequestSummonSignResponse`
- `SignInfo`, `SignCellInfo`, `SignData`, `MatchingParameter`
- Push notifications: `PushRequestRemoveSign`, `PushRequestSummonSign`

### Administration/diagnostics
- `GetServiceStatus`, `RequestGetConnectionCount` / `RequestGetConnectionCountResponse`
- `RequestDisconnectUser`, `RequestDisconnectAllUser`
- `RequestMeasureUploadBandwidth` / `RequestMeasureUploadBandwidthResponse`
- `RequestMeasureDownloadBandwidth` / `RequestMeasureDownloadBandwidthResponse`
- `RequestSendMessageToPlayers` and language/all-player variants
- `RequestSendPlayerList`, `NRLogUploadRequest`, `NRLoggingMessage`

## Separate Xbox networking evidence

The same extraction includes Xbox networking symbols and diagnostics such as `XSessionSearchEx`, `XNetInAddrToXnAddr`, `XNetXnAddrToInAddr`, `XNetRegisterInAddr`-related logging, session member synchronization, and `User.Privilege.MultiplayerSessions`.

This indicates that Xbox networking/session facilities are present in the binary. It does not establish which functions are used for DS2 gameplay transport, nor does it reveal a server hostname, port, XNKID, session key, or peer packet format.

## What this extraction does not reveal

- Protobuf field numbers, field types, required/optional status, oneof groups, or serialization framing.
- The actual bootstrap/login DNS name or destination port for this build.
- Whether each symbol is used in the shipping code path.
- Authentication requirements, cryptographic challenge contents, certificates, or token formats.
- The exact boundary between title-service coordination and Xbox peer-to-peer gameplay traffic.

Do not implement fabricated success replies or hardcode PC/SotFS hostnames and ports from this inventory.

## Next reverse-engineering tasks

1. Recover the protobuf descriptors or generated registration tables from the Xbox 360 executable and map message type IDs to descriptors.
2. Trace references/call sites for `RequestQueryLoginServerInfo`, `RequestHandshake`, and `RequestCheckLogin` to establish call order and transport.
3. Inspect the Xbox 360 build's endpoint configuration and socket creation call sites; record any candidate endpoint as a hypothesis until corroborated by a console capture.
4. Capture metadata from the actual RGH console during an online-menu attempt and compare it with an idle baseline.
5. Only then implement a minimal compatible handshake and test it against the game.

## Evidence classification

| Finding | Classification |
|---|---|
| Fully qualified protobuf message symbols appear in supplied extraction | Observed in supplied XEX string output |
| Xbox networking/session API symbols appear in supplied extraction | Observed in supplied XEX string output |
| Those protobuf messages are used by the shipping online flow | Not yet proven |
| Specific endpoint, port, framing, and field tags | Unknown |
| Successful Xbox 360 login or multiplayer through replacement service | Not implemented / not tested |
