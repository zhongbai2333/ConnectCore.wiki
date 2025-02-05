# Packet Format

```python
{
    "s": sID,                               # 数据包编号，确认数据发送正确
    "type": ("TYPE", "STATUS"),             # 数据包类型标识符，定义见下文。
    "to": ("SERVER_ID", "PLUGIN_ID"),       # 数据包目标
    "from": ("SERVER_ID", "PLUGIN_ID"),     # 数据包来源
    "data": {
        "payload": Data,                    # 数据载荷，内容根据数据包类型变化。
        "timestamp": Timestamp,             # 时间戳，用于标识数据发送的时间。
        "checksum": Checksum                # 数据校验和，用于验证数据完整性。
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