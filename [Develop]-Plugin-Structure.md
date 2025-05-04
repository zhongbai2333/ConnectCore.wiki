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

    Called when a new child server connects, and a ID of child servers is passed in.

    **Args:**
    > `server_id`: A ID of child servers

    ```python
    def new_connect(server_id):
        """New connection"""
        _control_interface.info(server_id)
    ```

4. ### **del_connect**

    Called when a child server disconnects, and a ID of child servers is passed in.

    **Args:**
    > `server_id`: A ID of child servers.

    ```python
    def del_connect(server_id):
        """Connection lost"""
        _control_interface.info(server_id)
    ```

5. ### **websockets_started**

    WebSocket started/connected successfully.
    On the server side, indicates startup succeeded.
    On the client side, indicates connection succeeded.

    ```python
    def websockets_started():
        """
        WebSocket started/connected successfully.
        On the server side, indicates startup succeeded.
        On the client side, indicates connection succeeded.
        """
        _control_interface.info("Websockets Started!")
    ```

6. ### **connected**

    Called when a child server successfully connects to the main server, with no arguments.

    ```python
    def connected():
        """Connected"""
        _control_interface.info("Connected!")
    ```

7. ### **disconnected**

    Called when a child server disconnects from the main server, with no arguments.

    ```python
    def disconnected():
        """Disconnected"""
        _control_interface.info("Disconnected!")
    ```

8. ### **recv_data**

    Called when data is received from a child server, with the server ID and data packet passed in.

    **Args:**
    > `server_id`: The ID of the child server.
    > `data`: The data packet.

    ```python
    def recv_data(server_id: str, data: dict):
        """Received data packet"""
        _control_interface.info(data)
    ```

9. ### **recv_file**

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

5. ### **websockets_started**

    WebSocket started/connected successfully.
    On the server side, indicates startup succeeded.
    On the client side, indicates connection succeeded.

    ```python
    def websockets_started():
        """
        WebSocket started/connected successfully.
        On the server side, indicates startup succeeded.
        On the client side, indicates connection succeeded.
        """
        _control_interface.info("Websockets Started!")
    ```

6. ### **recv_data**

    This is called when data is received from a subserver, passing the subserver ID and data packet.

    **Args:**
    > `server_id`: Subserver ID  
    > `data`: Data packet

    ```python
    def recv_data(server_id: str, data: dict):
        """Received data packet"""
        _control_interface.info(data)
    ```

7. ### **recv_file**

    This is called when a file is received from a subserver, passing the subserver ID and file save path.

    **Args:**
    > `server_id`: Subserver ID  
    > `file`: File save path

    ```python
    def recv_file(server_id: str, file: str):
        """Received file"""
        _control_interface.info(file)
    ```