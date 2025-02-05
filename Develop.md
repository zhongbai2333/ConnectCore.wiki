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


***

# API

## Account

`connect_core.api.account`

Server-side key-related interfaces

1. ### **analyze_password**

    Analyzes the initialization key.

    **Args:**
    >key (str): The key

    **Returns:**
    >dict: Initialization dictionary

    ```python
    def analyze_password(key: str) -> dict:
    """
    Analyzes the initialization key.

    Args:
        key (str): The key
    :return: Initialization dictionary
    """
    ```

2. ### **get_password**

    Retrieves the initialization key.

    **Returns:**
    >str: The key string

    ```python
    def get_password() -> str:
    """
    Retrieves the initialization key.

    :return str: The key string
    """
    ```

3. ### **get_register_password**

    Retrieves the initialization temporary key.

    **Returns:**
    >str: The key string

    ```python
    def get_register_password() -> str:
    """
    Retrieves the initialization temporary key.

    :return: The key string
    """
    ```

## Data Packet

`connect_core.api.data_packet`

Data packet-related code

1. ### **Class** **DataPacket**

    Data packet class containing packet type and content.

    Predefined types and content:

    ```python
    self.TYPE_TEST_CONNECT = (-1, 0)
    self.TYPE_PING = (0, 1)
    self.TYPE_PONG = (0, 2)
    self.TYPE_CONTROL_STOP = (1, 0)
    self.TYPE_CONTROL_RELOAD = (1, 1)
    self.TYPE_CONTROL_MAINTENANCE = (1, 2)
    self.TYPE_CONTROL_RESUME = (1, 3)
    self.TYPE_REGISTER = (2, 0)
    self.TYPE_REGISTERED = (2, 1)
    self.TYPE_REGISTER_ERROR = (2, 2)
    self.TYPE_LOGIN = (3, 0)
    self.TYPE_LOGINED = (3, 1)
    self.TYPE_NEW_LOGIN = (3, 2)
    self.TYPE_DEL_LOGIN = (3, 3)
    self.TYPE_LOGIN_ERROR = (3, 4)
    self.TYPE_DATA_SEND = (4, 0)
    self.TYPE_DATA_SENDOK = (4, 1)
    self.TYPE_DATA_ERROR = (4, 2)
    self.TYPE_FILE_SEND = (5, 0)
    self.TYPE_FILE_SENDING = (5, 1)
    self.TYPE_FILE_SENDOK = (5, 2)
    self.TYPE_FILE_ERROR = (5, 3)

    self.DEFAULT_TO_FROM = ("-----", "-----")
    self.DEFAULT_SERVER = ("-----", "system")
    self.DEFAULT_ALL = ("all", "system")
    ```

    Details can be found in: [Packet Format](https://github.com/zhongbai2333/ConnectCore/wiki/Develop#packet-format).

2. ### **DataPacket.get_data_packet**

    Gets the data packet format.

    **Args:**
    >Type (tuple): The packet type and status  
    >ToInfo (tuple): Target information of the packet  
    >FromInfo (tuple): Source information of the packet  
    >Data (any): Data content

    **Returns:**
    >dict: Data packet dictionary

    ```python
    def get_data_packet(
        self, Type: tuple, ToInfo: tuple, FromInfo: tuple, Data: any
    ) -> dict:
        """
        Gets the data packet format.

        Args:
            Type (tuple): The packet type and status
            ToInfo (tuple): Target information of the packet
            FromInfo (tuple): Source information of the packet
            Data (any): Data content
        :return: Data packet dictionary
        """
    ```

3. ### **DataPacket.get_history_packet**

    Gets historical data packets.

    **Args:**
    >server_id (str): Server ID  
    >old_sid (int): Old SID

    **Returns:**
    >list: Historical data packets

    ```python
    def get_history_packet(self, server_id: str, old_sid: int) -> list:
        """
        Gets historical data packets.

        Args:
            server_id (str): Server ID
            old_sid (int): Old SID
        :return: Historical data packets
        """
    ```

4. ### **DataPacket.add_recv_packet**

    Adds received data packets.

    **Args:**
    >server_id (str): Server ID  
    >packet (dict): The data packet

    ```python
    def add_recv_packet(self, server_id: str, packet: dict) -> None:
        """
        Adds received data packets.

        Args:
            server_id (str): Server ID
            packet (dict): The data packet
        """
    ```

5. ### **DataPacket.del_server_id**

    Deletes data packets for a specified server ID.

    **Args:**
    >server_id (str): Server ID

    ```python
    def del_server_id(self, server_id: str) -> None:
        """
        Deletes data packets for a specified server ID.

        Args:
            server_id (str): Server ID
        """
    ```

6. ### **DataPacket.get_file_hash**

    Gets the hash value of a specified file. Default uses 'sha256' algorithm.

    **Args:**
    >file_path (str): File path  
    >algorithm (str): Hash algorithm, default is 'sha256'

    **Returns:**
    >str: File hash value, returns None if the file doesn't exist.

    ```python
    def get_file_hash(self, file_path, algorithm="sha256") -> str | None:
        """
        Gets the file hash value.

        Args:
            file_path (str): File path
            algorithm (str): Hash algorithm, default is 'sha256'

        Returns:
            str: File hash value, returns None if the file doesn't exist.
        """
    ```

7. ### **DataPacket.verify_file_hash**

    Verifies whether the hash value of a specified file matches the expected hash. Default uses 'sha256' algorithm.

    **Args:**
    >file_path (str): File path  
    >expected_hash (str): Expected hash value  
    >algorithm (str): Hash algorithm, default is 'sha256'

    **Returns:**
    >bool: Returns True if the hash matches, otherwise returns False.

    ```python
    def verify_file_hash(self, file_path, expected_hash, algorithm="sha256") -> bool:
        """
        Verifies the file hash.

        Args:
            file_path (str): File path
            expected_hash (str): Expected hash value
            algorithm (str): Hash algorithm, default is 'sha256'

        Returns:
            bool: Returns True if the hash matches, otherwise returns False.
        """
    ```

8. ### **DataPacket.generate_md5_checksum**

    Verifies the MD5 checksum of a file.

    **Args:**
    >data (bytes): The data to checksum

    **Returns:**
    >str: MD5 checksum value

    ```python
    def generate_md5_checksum(self, data):
        """
        Verifies the MD5 checksum of the data.

        Args:
            data: The data to checksum

        Returns:
            str: MD5 checksum value
        """
    ```

9. ### **DataPacket.verify_md5_checksum**

    Verifies whether the data matches a given MD5 checksum.

    **Args:**
    >data (bytes): The data to check  
    >checksum (str): The expected MD5 checksum

    **Returns:**
    >bool: Returns True if the checksum matches, otherwise returns False.

    ```python
    def verify_md5_checksum(self, data, checksum) -> bool:
        """
        Verifies if the data matches the given MD5 checksum.

        Args:
            data: The data to check.
            checksum: The expected MD5 checksum.

        Returns:
            bool: True if the checksum matches, otherwise False.
        """
    ```

## Interface

`connect_core.api.interface`

Controller interface module

1. ### **Class** **ControlInterface**

    Controller interface class

2. ### **ControlInterface.get_config**

    Gets the configuration file.

    **Args:**
    >config_path (str): Configuration file path, defaults to the plugin or server's default config path

    **Returns:**
    >dict: Configuration file dictionary

    ```python
    def get_config(self, config_path: str = None) -> dict:
        """
        Gets the configuration file.

        Args:
            config_path (str): Configuration file path, defaults to the plugin or server's default config path

        Returns:
            dict: Configuration file dictionary
        """
    ```

3. ### **ControlInterface.save_config**

    Saves the configuration file.

    **Args:**
    >config_data (dict): New configuration dictionary  
    >config_path (str): Configuration file path, defaults to the plugin or server's default config path

    ```python
    def save_config(self, config_data: dict, config_path: str = None) -> None:
        """
        Saves the configuration file.

        Args:
            config_data (dict): New configuration dictionary
            config_path (str): Configuration file path, defaults to the plugin or server's default config path
        """
    ```

4. ### **ControlInterface.translate**

    Get a translation item

    **Args:**
    >key (str): Translation file key  
    >*args (tuple): Fields to insert

    **Returns:**
    >str: Translated text

    ```python
    def translate(self, key: str, *args) -> str:
        """
        Get a translation item.

        Args:
            key (str): Translation file key
            *args (tuple): Fields to insert

        Returns:
            str: Translated text
        """
    ```

5. ### **ControlInterface.tr**

    Get a translation item | Alias for `translate` function

    **Args:**
    >key (str): Translation file key  
    >*args (tuple): Fields to insert

    **Returns:**
    >str: Translated text

    ```python
    def tr(self, key: str, *args):
        """
        Get a translation item | Alias for `translate` function.

        Args:
            key (str): Translation file key
            *args (tuple): Fields to insert

        Returns:
            str: Translated text
        """
    ```

6. ### **ControlInterface.info**

    Output INFO level log message

    **Args:**
    >msg (any): Log message content.

    ```python
    def info(self, msg: any):
        """
        Output INFO level log message.

        Args:
            msg (any): Log message content.
        """
    ```

7. ### **ControlInterface.warn**

    Output WARN level log message

    **Args:**
    >msg (any): Log message content.

    ```python
    def warn(self, msg: any):
        """
        Output WARN level log message.

        Args:
            msg (any): Log message content.
        """
    ```

8. ### **ControlInterface.error**

    Output ERROR level log message

    **Args:**
    >msg (any): Log message content.

    ```python
    def error(self, msg: any):
        """
        Output ERROR level log message.

        Args:
            msg (any): Log message content.
        """
    ```

9. ### **ControlInterface.debug**

    Output DEBUG level log message

    **Args:**
    >msg (any): Log message content.

    ```python
    def debug(self, msg: any):
        """
        Output DEBUG level log message.

        Args:
            msg (any): Log message content.
        """
    ```

10. ### **ControlInterface.is_server**

    Check if it's a server

    **Returns:**
    >bool: Yes/No

    ```python
    def is_server(self) -> bool:
        """
        Check if it's a server.

        Returns:
            bool: Yes/No
        """
    ```

11. ### **ControlInterface.get_server_list**

    Get the server list.

    **Returns:**
    >list: Server list.

    ```python
    def get_server_list(self) -> list:
        """
        Get the server list.
        
        Returns:
            list: Server list.
        """
    ```

12. ### **ControlInterface.get_server_id**

    Get the server ID of the client.

    **Returns:**
    >str: Server ID.

    ```python
    def get_server_id(self) -> str:
        """
        Get the server ID from the client.

        Returns:
            str: Server ID.
        """
    ```

13. ### **ControlInterface.add_command**

    Add a command to the command line interface.

    **Args:**
    >command (str): Command name.  
    >func (callable): Function corresponding to the command.

    ```python
    def add_command(self, command: str, func: callable):
        """
        Add a command to the command line interface.

        Args:
            command (str): Command name.
            func (callable): Function corresponding to the command.
        """
    ```

14. ### **ControlInterface.remove_command**

    Remove a command from the command line interface.

    **Args:**
    >command (str): Command name.

    ```python
    def remove_command(self, command: str):
        """
        Remove a command from the command line interface.

        Args:
            command (str): Command name.
        """
    ```

15. ### **ControlInterface.set_prompt**

    Set the command line prompt.

    **Args:**
    >prompt (str): Content of the command line prompt.

    ```python
    def set_prompt(self, prompt: str):
        """
        Set the command line prompt.

        Args:
            prompt (str): Content of the command line prompt.
        """
    ```

16. ### **ControlInterface.set_completer_words**

    Set the command line autocompletion dictionary.

    **Args:**
    >words (dict): Command line autocompletion dictionary content.

    ```python
    def set_completer_words(self, words: dict):
        """
        Set the command line autocompletion dictionary.

        Args:
            words (dict): Command line autocompletion dictionary content.
        """
    ```

17. ### **ControlInterface.flush_cli**

    Clear the command line interface.

    ```python
    def flush_cli(self):
        """
        Clear the command line interface.
        """
    ```

18. ### `Class` **PluginControlInterface**

    Plugin control interface, inheriting from `CoreControlInterface`.

    **Args:**
    >sid (str): Plugin ID  
    >sinfo (dict): Plugin information  
    >self_path (str): Path of the plugin  
    >config_path (str): Configuration file path

    ```python
    class PluginControlInterface(CoreControlInterface):
        def __init__(self, sid: str, sinfo: dict, self_path: str, config_path: str):
            """
            Plugin control interface

            Args:
                sid (str): Plugin ID
                sinfo (dict): Plugin information
                self_path (str): Path of the plugin
                config_path (str): Configuration file path
            """
            # Import
            super().__init__()
    ```

19. ### **PluginControlInterface.send_data**

    Send a message to the specified server.

    **Args:**
    >server_id (str): Unique identifier for the target server.  
    >plugin_id (str): Unique identifier for the plugin on the target server.  
    >data (str): Data to be sent.

    ```python
    def send_data(self, server_id: str, plugin_id: str, data: dict):
        """
        Send a message to the specified server.

        Args:
            server_id (str): Unique identifier for the target server.
            plugin_id (str): Unique identifier for the plugin on the target server.
            data (str): Data to be sent.
        """
    ```

20. ### **PluginControlInterface.send_file**

    Send a file to the specified server.

    **Args:**
    >server_id (str): Unique identifier for the target server.  
    >plugin_id (str): Unique identifier for the plugin on the target server.  
    >file_path (str): Directory of the file to be sent.  
    >save_path (str): Destination path to save the file.

    ```python
    def send_file(
        self, server_id: str, plugin_id: str, file_path: str, save_path: str
    ):
        """
        Send a file to the specified server.

        Args:
            server_id (str): Unique identifier for the target server.
            plugin_id (str): Unique identifier for the plugin on the target server.
            file_path (str): Directory of the file to be sent.
            save_path (str): Destination path to save the file.
        """
    ```

21. ### **PluginControlInterface.get_history_packet**

    Get the history data packet.

    **Args:**
    >str: Server ID

    **Returns:**
    >dict: Data packet

    ```python
    def get_history_packet(self, server_id: str = None) -> list | None:
        """
        Get the history data packet. No parameters needed from the client.

        Args:
            server_id (str): Server ID

        Returns:
            dict: Data packet
        """
    ```

---

## MCDR

`connect_core.api.mcdr`

MCDR plugin API.

1. ### **get_plugin_control_interface**

    Get the plugin control interface.

    **Args:**
    >sid (str): Server ID  
    >enter_point (str): Entry point  
    >mcdr (PluginServerInterface): MCDR interface

    **Returns:**
    >PluginControlInterface: Plugin control interface

    ```python
    def get_plugin_control_interface(sid: str, enter_point: str, mcdr: PluginServerInterface) -> PluginControlInterface:
        """
        Get the plugin control interface.

        Args:
            sid (str): Plugin ID
            enter_point (str): Entry point
            mcdr (PluginServerInterface): MCDR interface

        Returns:
            PluginControlInterface: Plugin control interface
        """
    ```

---

## Plugin

`connect_core.api.plugin`

Control plugin API.

1. ### **unload_plugin**

    Unload a plugin.

    **Args:**
    >sid (str): Server ID

    ```python
    def unload_plugin(sid: str):
        """
        Unload a plugin.

        Args:
            sid (str): Plugin ID
        """
    ```

2. ### **reload_plugin**

    Reload a plugin.

    **Args:**
    >sid (str): Server ID

    ```python
    def reload_plugin(sid: str):
        """
        Reload a plugin.

        Args:
            sid (str): Plugin ID
        """
    ```

3. ### **get_plugins**

    Get the list of plugins.

    **Returns:**
    >dict: List of plugins

    ```python
    def get_plugins() -> dict:
        """
        Get the list of plugins.

        :return: List of plugins
        """
    ```

---

## RSA

`connect_core.api.rsa`

RSA encryption module.

1. ### **rsa_encrypt**

    Encrypt data using RSA.

    **Args:**
    >data (bytes): The data to encrypt.

    **Returns:**
    >bytes: Encrypted data.

    **Exceptions:**
    >InvalidToken: Raised if the password is not initialized or an initialization error occurs.

    ```python
    def aes_encrypt(data: bytes) -> bytes:
        """
        Encrypt data.

        Args:
            data (bytes): The data to encrypt.

        Returns:
            bytes: Encrypted data.

        Exceptions:
            InvalidToken: Raised if the password is not initialized or an initialization error occurs.
        """
    ```

2. ### **aes_decrypt**

    Decrypt data using RSA.

    **Args:**
    >data (bytes): The data to decrypt.

    **Returns:**
    >bytes: Decrypted data.

    **Exceptions:**
    >InvalidToken: Raised if the password is not initialized, data is empty, or decryption fails.

    ```python
    def aes_decrypt(data: bytes) -> bytes:
        """
        Decrypt data.

        Args:
            data (bytes): The data to decrypt.

        Returns:
            bytes: Decrypted data.

        Exceptions:
            InvalidToken: Raised if the password is not initialized, data is empty, or decryption fails.
        """
    ```

---

## Tools

`connect_core.api.tools`

Utility tools.

1. ### **new_thread**

    Start a new thread to run the decorated function, supporting both class methods and normal functions.

    ```python
    def new_thread(arg: Optional[Union[str, Callable]] = None):
        """
        Start a new thread to run the decorated function, supporting both class methods and normal functions.
        """
    ```

2. ### **auto_trigger**

   Starts a new thread to run the decorated function at regular intervals, supporting both class methods and regular functions.

   ```python
   def auto_trigger(interval: float, thread_name: Optional[str] = None):
       """
       Starts a new thread to run the decorated function at regular intervals, 
       supporting both class methods and regular functions.
       """
   ```

3. ### **restart_program**

   Restarts the program by re-running the current script using the current Python interpreter.

   ```python
   def restart_program() -> None:
       """
       Restarts the program by re-running the current script using the current Python interpreter.
       """
   ```

4. ### **check_file_exists**

   Checks if a specific file exists in the directory.

   **Args**:
   > file_path (str): The file path.

   **Returns**:
   > bool: Returns True if the file exists, otherwise False.

   ```python
   def check_file_exists(file_path) -> bool:
       """
       Checks if a specific file exists in the directory.

       Args:
           file_path (str): The file path.

       Returns:
           bool: Returns True if the file exists, otherwise False.
       """
   ```

5. ### **append_to_path**

   If the given path is a directory, appends the filename to that path.

   **Args**:
   > path (str): The path to check and modify.  
   > filename (str): The filename to append if the path is a directory.

   **Returns**:
   > str: The modified path.

   ```python
   def append_to_path(path, filename) -> str:
       """
       If the given path is a directory, appends the filename to that path.
       :param path: The path to check and modify.
       :param filename: The filename to append if the path is a directory.
       :return: The modified path.
       """
   ```

6. ### **encode_base64**

   Encodes the input data in Base64.

   **Args**:
   > data (str): The byte data to encode.

   **Returns**:
   > str: The encoded string.

   ```python
   def encode_base64(data: str) -> str:
       """
       Encodes the input data in Base64.

       Args:
           data (str): The byte data to encode.
       :return: The encoded string.
       """
   ```

7. ### **decode_base64**

   Decodes the Base64-encoded data.

   **Args**:
   > encoded_data (str): The Base64-encoded string.

   **Returns**:
   > str: The decoded byte data.

   ```python
   def decode_base64(encoded_data: str) -> str:
       """
       Decodes the Base64-encoded data.

       Args:
           encoded_data(str): The Base64-encoded string.
       :return: The decoded byte data.
       """
   ```

8. ### **get_all_internal_ips**

   Retrieves all internal IP addresses from the network interfaces.

   **Returns**:
   > list: A list of all internal IP addresses.

   ```python
   def get_all_internal_ips() -> list:
       """
       Retrieves all internal IP addresses from the network interfaces.
       :return: A list of all internal IP addresses.
       """
   ```

9. ### **get_external_ip**

   Retrieves the public IP address.

   **Returns**:
   > str: A public IP address.

   ```python
   def get_external_ip() -> str:
       """
       Retrieves the public IP address.
       :return: A public IP address.
       """
   ```

# Plugin Structure

Plugins that support both `MCDR Mode` and `Hybrid Mode` (which supports both `MCDR Mode` and `Standalone Mode`) can be uploaded to the `MCDR Plugin List Repository`, as this complies with the standard.

However, if the plugin only supports `Standalone Mode`, please do not upload it, as it does not meet the contribution criteria for the plugin list repository. Thank you!

## Standalone Mode

In Standalone Mode, **ConnectCore** reads the `connectcore.plugin.json` file inside the `.mcdr` file in the `Plugins` folder to retrieve the entry point information, and it reads details such as the plugin ID and version number. To maintain compatibility with MCDR, the following format is used:

```json
{
    "id": "example_plugin",
    "version": "0.0.1",
    "name": "CliCore",
    "description": {
        "en_us": "An Example Plugin about ConnectCore",
        "zh_cn": "ConnectCore的实例插件"
    },
    "author": "zhongbai233",
    "link": "https://github.com/zhongbai2333/ExamplePlugin",
    "dependencies": {},
    "entrypoint": "example_plugin.connectcore.entry",
    "archive_name": "ExamplePlugin-v{version}.mcdr",
    "resources": [
        "lang",
        "LICENSE"
    ]
}
```

### Standalone Mode Notes

- **ConnectCore** only accepts `.mcdr` compressed plugin packages. Other formats will not load properly.
- If you want your plugin to be compatible with both **ConnectCore's Standalone Mode** and **MCDR Mode**, you can include both `mcdreforged.plugin.json` and `connectcore.plugin.json` files in the root directory.
- **Note**: In `MCDR Mode`, the loading and unloading of plugins is entirely managed by MCDR, so you need to ensure that your plugin works correctly under `MCDR`. The `connectcore.plugin.json` file is not used in `MCDR Mode`, meaning you can omit it for that mode.
- For a more seamless experience, it is recommended to include both files, allowing you to use the `python -m mcdreforged pack -o Path` command to package your plugin.
- **Note**: If you are using `MCDReforged`'s packaging feature, make sure to add the following configuration to the `resources` section in `mcdreforged.plugin.json`:

```json
"resources": [
    "lang",
    "connectcore.plugin.json",
    "LICENSE"
]
```

## Standalone Mode Entry Points

1. ### **on_load**

    Called when the plugin is loaded, and the control interface object is passed in.

    **Args:**
    > `control_interface`: The control interface object, which contains the plugin's control methods.

    ```python
    def on_load(control_interface):
        """Load"""
        global _control_interface
        _control_interface = control_interface
        _control_interface.info("Hello World! This is Plugin!!!!!!")
    ```

2. ### **on_unload**

    Called when the plugin is unloaded, with no arguments.

    ```python
    def on_unload():
        """Unload"""
        _control_interface.info("Bye!")
    ```

3. ### **new_connect**

    Called when a new child server connects, and a list of child servers is passed in.

    **Args:**
    > `server_list`: A list of child servers, each containing a server ID.

    ```python
    def new_connect(server_list):
        """New connection"""
        _control_interface.info(server_list)
    ```

4. ### **del_connect**

    Called when a child server disconnects, and a list of child servers is passed in.

    **Args:**
    > `server_list`: A list of child servers, each containing a server ID.

    ```python
    def del_connect(server_list):
        """Connection lost"""
        _control_interface.info(server_list)
    ```

5. ### **connected**

    Called when a child server successfully connects to the main server, with no arguments.

    ```python
    def connected():
        """Connected"""
        _control_interface.info("Connected!")
    ```

6. ### **disconnected**

    Called when a child server disconnects from the main server, with no arguments.

    ```python
    def disconnected():
        """Disconnected"""
        _control_interface.info("Disconnected!")
    ```

7. ### **recv_data**

    Called when data is received from a child server, with the server ID and data packet passed in.

    **Args:**
    > `server_id`: The ID of the child server.
    > `data`: The data packet.

    ```python
    def recv_data(server_id: str, data: dict):
        """Received data packet"""
        _control_interface.info(data)
    ```

8. ### **recv_file**

    Called when a file is received from a child server, with the server ID and file save path passed in.

    **Args:**
    > `server_id`: The ID of the child server.
    > `file`: The file save path.

    ```python
    def recv_file(server_id: str, file: str):
        """Received file"""
        _control_interface.info(file)
    ```

## MCDR Mode

In **MCDR** mode, **ConnectCore** operates as a prerequisite plugin, so there's no need for the `connectcore.plugin.json` file. The `PluginControlInterface` is obtained through the **ConnectCore** API, rather than being passed as an argument via the `on_load` function.

```json
{
    "id": "example_plugin",
    "version": "0.0.1",
    "name": "CliCore",
    "description": {
        "en_us": "An Example Plugin about ConnectCore",
        "zh_cn": "ConnectCore的实例插件"
    },
    "author": "zhongbai233",
    "link": "https://github.com/zhongbai2333/ExamplePlugin",
    "dependencies": {
        "connect_core": "*"
    },
    "entrypoint": "example_plugin.mcdr.entry",
    "archive_name": "ExamplePlugin-v{version}.mcdr",
    "resources": [
        "lang",
        "connectcore.plugin.json",
        "LICENSE"
    ]
}
```

### **MCDR Mode** Notes

- Make sure to add **ConnectCore** in the `dependencies` section to avoid loading errors.
- In **MCDR mode**, **ConnectCore** and **your plugin** are essentially two independent plugins with a dependency relationship. After development, you can upload them to the `MCDR` plugin list collection repository.

## MCDR Mode Entrypoints

1. ### **Get Plugin Control Interface**

    In **MCDR mode**, you can obtain the plugin control interface through `get_plugin_control_interface`, and then use this interface to call **ConnectCore**'s methods.

    **Note**: In **MCDR mode**, the `info`, `warn`, `error`, and `debug` methods in `PluginControlInterface` actually call `PluginServerInterface.logger.info`, `warn`, `error`, and `debug` in your plugin. Thus, you don't need to worry about supporting both `_control_interface.info` and `PluginServerInterface.logger.info` in **Mixed Mode**—they are universal.

    The `get_plugin_control_interface` function requires the following parameters:

    **Args:**
    > `sid` (str): Server ID  
    > `enter_point` (str): Entrypoint  
    > `mcdr` (PluginServerInterface): MCDR Interface

    **Returns:**
    > `PluginControlInterface`: The plugin control interface

    ```python
    def get_plugin_control_interface(
        sid: str, enter_point: str, mcdr: PluginServerInterface
    ) -> PluginControlInterface:
        """
        Get the plugin control interface

        Args:
            sid (str): Plugin ID
            enter_point (str): Entrypoint
            mcdr (PluginServerInterface): MCDR Interface
        Returns:
            PluginControlInterface: Plugin control interface
        """
    ```

    **Note**: The entry point passed in should be your plugin's entry point, not MCDR's. In **MCDR mode**, **ConnectCore** won't read `on_load` and `on_unload`, so the entry point function and MCDR entry point functions are different. Writing identical ones won't cause any conflict.

    ```python
    from mcdreforged.api.all import *
    from connect_core.api.mcdr import get_plugin_control_interface

    # MCDR Start point
    def on_load(server: PluginServerInterface, _):
        global __mcdr_server, _control_interface
        __mcdr_server = server
        _control_interface = get_plugin_control_interface(
            "example_plugin", 
            "example_plugin.mcdr.entry", 
            server)

        _control_interface.info("Hello")
    ```

### Subsequent Entrypoints Are the Same as **Independent Mode**

1. ### **new_connect**

    This is called when a new subserver connects, passing the subserver list.

    **Args:**
    > `server_list`: List of subservers, containing their IDs.

    ```python
    def new_connect(server_list):
        """New connection"""
        _control_interface.info(server_list)
    ```

2. ### **del_connect**

    This is called when a subserver disconnects, passing the subserver list.

    **Args:**
    > `server_list`: List of subservers, containing their IDs.

    ```python
    def del_connect(server_list):
        """Connection lost"""
        _control_interface.info(server_list)
    ```

3. ### **connected**

    This is called when a subserver successfully connects to the main server, with no arguments.

    ```python
    def connected():
        """Connection successful"""
        _control_interface.info("Connected!")
    ```

4. ### **disconnected**

    This is called when a subserver disconnects from the main server, with no arguments.

    ```python
    def disconnected():
        """Disconnected"""
        _control_interface.info("Disconnected!")
    ```

5. ### **recv_data**

    This is called when data is received from a subserver, passing the subserver ID and data packet.

    **Args:**
    > `server_id`: Subserver ID  
    > `data`: Data packet

    ```python
    def recv_data(server_id: str, data: dict):
        """Received data packet"""
        _control_interface.info(data)
    ```

6. ### **recv_file**

    This is called when a file is received from a subserver, passing the subserver ID and file save path.

    **Args:**
    > `server_id`: Subserver ID  
    > `file`: File save path

    ```python
    def recv_file(server_id: str, file: str):
        """Received file"""
        _control_interface.info(file)
    ```