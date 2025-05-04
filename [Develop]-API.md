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

## Config

`connect_core.api.config`

Code related to configuration file generation

1. ### **Exception** `ConfigError`

   Base exception class for configuration-related errors

   ```python
   class ConfigError(Exception):
       """Base exception class for configuration-related errors"""
   ```

2. ### **Exception** `ConfigTypeError`

   Exception raised when a configuration field has the wrong type

   ```python
   class ConfigTypeError(ConfigError):
       """Configuration type error"""
   ```

3. ### **Exception** `ConfigValidationError`

   Exception raised when configuration validation fails

   ```python
   class ConfigValidationError(ConfigError):
       """Configuration validation error"""
   ```

4. ### **Class** `Field`

   Descriptor for a configuration field

   ```python
   class Field:
       """Descriptor for a configuration field"""

       def __init__(self, default: Any, description: str = ""):
           self.default = default
           self.description = description
   ```

5. ### **Class** `BaseConfig`

   Main base class for configuration files

   **Args:**

   > config\_path (str): Directory or path where the configuration file is stored

   ```python
   class BaseConfig(metaclass=BaseConfigMeta):
       __config_path__: str = "config.yml"  # Class-level default path

       def __init__(self, config_path: str = None, **kwargs):
           """
           Initialize the object and store the path

           Args:
               config_path (str): Path to the configuration file; defaults to "config.yml"
           """
           ...
   ```

6. ### **BaseConfig.load**

   Load a configuration file

   **Args:**

   > config\_path (str): Path to the configuration file; defaults to the class’s `__config_path__`

   ```python
   @classmethod
   def load(cls: Type[T], config_path: str = None) -> T:
       """
       Load configuration from YAML; if any fields are missing, auto-fill them
       and write back to the file

       Args:
           config_path (str): Path to the configuration file; defaults to the class’s
                              internal `__config_path__`
       """
       ...
   ```

7. ### **BaseConfig.save**

   Save the configuration file

   **Args:**

   > config\_path (str): Path to save the configuration file; defaults to the class’s `__config_path__`

   ```python
   def save(self, config_path: str = None):
       """
       Save configuration as annotated YAML

       Args:
           config_path (str): Path to save the configuration file; defaults to the class’s
                              internal `__config_path__`
       """
       ...
   ```

8. ### **BaseConfig.update**

   Update multiple configuration items at once

   **Args:**

   > \*\*kwargs: Configuration items to update

   ```python
   def update(self, **kwargs):
       """
       Batch update configuration

       Args:
           kwargs: Configuration items to update
       """
       ...
   ```

9. ### **BaseConfig.print\_config**

   Print all current configuration items

   ```python
   def print_config(self):
       """Print the current configuration"""
       ...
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

    Retrieves the configuration file. If the configuration file does not exist or is empty, it will not be written to the configuration file. Please use `save_config` to initialize.

    **Args:**
    > key (str): The name of the configuration item, defaults to "all", which means reading all configuration items.  
    > default (any): The default value, which will be returned and written to the configuration file if the configuration item does not exist.
    > config_path (str): The directory of the configuration file, defaults to the plugin or server's default config path.  

    **Returns:**
    > dict: The configuration file in the form of a dictionary.

    ```python
    def get_config(self, config_path: str = None) -> dict:
        """
        Retrieves the configuration file. If the configuration file does not exist or is empty, it will not be written to the configuration file. Please use `save_config` to initialize.

        Args:
            key (str): The name of the configuration item, defaults to "all", which means reading all configuration items.
            default (any): The default value, which will be returned and written to the configuration file if the configuration item does not exist.
            config_path (str): The directory of the configuration file, defaults to the plugin or server's default config path.

        Returns:
            dict: The configuration file in the form of a dictionary.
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

    Refresh the command line to complete the dictionary.

    ```python
    def flush_cli(self) -> None:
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

            self.sid = sid
            self.self_path = self_path
            self.config_path = config_path
            self.mcdr = mcdr
    ```

19. ### **PluginControlInterface.send_data**

    Send a message to the specified server.

    **Args:**
    >server_id (str): Unique identifier for the target server.  
    >plugin_id (str): Unique identifier for the plugin on the target server.  
    >data (dict): Data to be sent.

    ```python
    def send_data(self, server_id: str, plugin_id: str, data: dict):
        """
        Send a message to the specified server.

        Args:
            server_id (str): Unique identifier for the target server.
            plugin_id (str): Unique identifier for the plugin on the target server.
            data (dict): Data to be sent.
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