# Packet Format

```json
{
    "s": sID,                   // Packet ID, used to confirm correct data transmission
    "type": ("TYPE", "STATUS"), // Packet type identifier, definitions below.
    "to": ("SERVER_ID", "PLUGIN_ID"), // Packet destination
    "from": ("SERVER_ID", "PLUGIN_ID"), // Packet source
    "data": {
        "payload": Data,        // Payload, content changes based on packet type.
        "timestamp": Timestamp, // Timestamp, used to mark the time of data transmission.
        "checksum": Checksum    // Data checksum, used to verify data integrity.
    }
}
```

## Packet Type and Status Definitions

### [-1] Test Packet

- `status`:
  - `[0] Test` - Test connection.

### [0] Basic Packet

- `status`:
  - `[0] Ping` - Ping packet.
  - `[1] Pong` - Pong packet.

### [1] Control Packet

- `status`:
  - `[0] Stop` - Request to close the connection or stop the service.
  - `[1] Reload` - Request to reload service configuration or modules.
  - `[2] Maintenance` - Enter maintenance mode, some services restricted.
  - `[3] Resume` - Resume normal service from maintenance mode.

### [2] Register Packet

- `status`:
  - `[0] Register` - Client requests registration operation.
  - `[1] FinishRegister` - Server confirms registration completion.
  - `[2] RegisterError` - Registration failed, providing error details.

### [3] Login Packet

- `status`:
  - `[0] Login` - Client requests login operation.
  - `[1] FinishLogin` - Server confirms login completion.
  - `[2] NewLogin` - New login on the server.
  - `[3] DelLogin` - Logout on the server.
  - `[4] LoginError` - Login failed, providing error details.

### [4] Data Packet

- `status`:
  - `[0] Send` - Request to send data.
  - `[1] SendOK` - Confirm data received.
  - `[2] DataError` - Data transmission failed, providing error details.

### [5] File Packet

- `status`:
  - `[0] Send` - Request to send file.
  - `[1] Sending` - File is being sent.
  - `[2] SendOK` - Confirm file received.
  - `[3] FileError` - File transmission failed, providing error details.

## Packet Flow

![Registration and Login Flow](https://github.com/zhongbai2333/ConnectCore/blob/master/doc/img/Register%26Login.png "Registration and Login Flow")