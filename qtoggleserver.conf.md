* [About](#about)
* [Example](#example)
* [File Format](#file-format)
* [Available Options](#available-options)
    * [`debug`](#debug)
    * [`public_url`](#public_url)
    * [`logging`](#logging)
    * [`core`](#core)
    * [`server`](#server)
    * [`persist`](#persist)
    * [`system`](#system)
    * [`frontend`](#frontend)
    * [`slaves`](#slaves)
    * [`webhooks`](#webhooks)
    * [`reverse`](#reverse)
    * [`event_handlers`](#event_handlers)
    * [`peripherals`](#peripherals)
    * [`ports`](#ports)
    * [`port_mappings`](#port_mappings)

---


## About

qToggleServer is normally started (indirectly, usually) with the following:

    qtoggleserver -c /path/to/qtoggleserver.conf

The `qtoggleserver.conf` file represents the main configuration of qToggleServer, although many other options are managed via the web app.

If running [qToggleOS](https://github.com/qtoggle/qtoggleos), see the [Configuration](https://github.com/qtoggle/qtoggleos/wiki/Configuration) page to locate the `qtoggleserver.conf` file.


## Example

You can use [`qtoggleserver.conf.sample`](https://github.com/qtoggle/qtoggleserver/blob/master/extra/qtoggleserver.conf.sample) as an example or as a starting point for your configuration.

The `qtoggleserver.conf.sample` file provides a minimal configuration file with the default values. You can also find it in your `share/qtoggleserver/extra` folder (whose location depends on the way you installed qToggleServer).


## File Format

The most common configuration file formats these days are either YAML, JSON or TOML (like `.ini` files). `qtoggleserver.conf` uses [HOCON](https://en.wikipedia.org/wiki/HOCON) which could be seen as a very relaxed cousin of JSON.

You can basically write JSON in your configuration file but you can omit commas (`,`) and quotation marks (`"`); you can also use the equal sign (`=`) instead of colon `(:)` for property name - value separators.


## Available Options

You can always find the definitions of all options that can go into `qtoggleserver.conf` in [`settings.py`](https://github.com/qtoggle/qtoggleserver/blob/master/qtoggleserver/conf/settings.py) in the source tree. It's Python but you can easily see what you can use as options.

#### `debug`

This is a boolean flag that enables or disables general debugging when running qToggleServer. You should not run a production setup with this flag set to `true`.

Defaults to `false`.

#### `public_url`

This is an optional string that indicates the fully qualified domain name of your qToggleServer setup. This option is used to create full paths to the web app.

Defaults to `null`.

#### `logging`

This option is a dictionary that configures logging throughout the entire server. See [logging-config-dictschema](https://docs.python.org/3.8/library/logging.config.html#logging-config-dictschema) for details on what you can put into this dictionary.

You probably don't need to change this option, unless you're doing some serious debugging or you need to alter the log format and/or destination.

#### `core`

Groups options that control the functionality of qToggleServer's core, mostly dealing with [qToggle API](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2) tweakable parameters.

#### `core.device_name.get_cmd`

Sets a command to be run to obtain the current device name. The command is expected to write the device name to standard output, in the following format:

    QS_NAME=<name>

Defaults to `null`, which disables external device name control support and uses the internal name.

#### `core.device_name.set_cmd`

Sets a command to be run when device name is updated via API. The command is expected to update the device name, passed to the command via the `QS_NAME` environment variable.

Defaults to `null`, which disables external device name control support and uses the internal name.

#### `core.passwords.set_cmd`

Sets a command to be run when a password is updated via API. The command will be the `QS_USERNAME` and `QS_PASSWORD` environment variables.

Defaults to `null`.

#### `core.tick_interval`

Indicates the _default_ value for the interval between update ticks. This represents how often to poll the registered ports, reading their values and updating associated expressions. It is specified as a number of milliseconds. This setting is also available as a device attribute.

Defaults to `50`

#### `core.persist_interval`

Indicates how often to save changed port values to the database. It is specified as a number of milliseconds. You may want to decrease this number if your system is prone to power failures and you want to reduce port value losses.

Defaults to `2000`

#### `core.event_queue_size`

Sets the maximum number of events that can be kept in a session queue. Increase this number if your setup generates a large bursts of events.

Defaults to `256`

#### `core.max_client_time_skew`

Sets the maximum accepted difference between a client's time and own time, when performing authentication. It is specified as a number of seconds. Only change this option if you know your clients can't keep a synchronized real/date time.

Defaults to `300`

#### `core.backup_support`

Enables or disables [backup & restore](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#backup--restore) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.history_support`

Enables or disables [history](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#history) support. Keep in mind that the persistence driver must also support history. Leave this enabled unless you want to explicitly disable history support.

Defaults to `true`.

#### `core.history_janitor_interval`

Configures the interval, in seconds, at which the [history](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#history) janitor routine will run. The routine will clean up samples that are older than the [retention](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#history_retention) limit. Decrease the value of this setting if your system generates a large number of samples that need to be cleaned up when expired.

Defaults to `3600`.

#### `core.listen_support`

Enables or disables [listening](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#listening) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.sequences_support`

Enables or disables [sequences](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#post-portsidsequence) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.tls_support`

Enables or disables [HTTPS (TLS)](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#https) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.virtual_ports`

Sets the maximum number of [virtual ports](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#virtual-ports). Setting this to `0` effectively disables virtual ports. Increase this value if the default value simply isn't enough for your setup.

Defaults to `1024`.

#### `core.device_attrs`

This is a list of dictionaries containing additional device attributes and their definitions.

Each dictionary contains at least two mandatory options:

 * `name`, representing the attribute name
 * `driver`, representing the Python path to the attribute definition driver class

Two more options are optional:

 * `group`, the group in which clients show the attribute, such as `"General"`
 * `order`, a number that places the attribute in its group and the group among the others

They replace any group and order the driver sets. See [Groups and Order](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.4#groups-and-order) for the standard groups and their order numbers.

The rest of the options are passed as arguments to the class constructor.

Defaults to `[]`.

#### `server`

Groups options that control the HTTP server.

#### `server.addr`

Sets the listening IP address. You probably don't want to change this value, unless you want to make your server listen only on localhost (`127.0.0.1`) and access it via a local reverse proxy.

Defaults to `0.0.0.0`, which enables listening on all network interfaces, regardless of their IP addresses.

#### `server.port`

Sets the listening TCP port. You can change it to `80` if you want to use the default HTTP port (you'll have to run `qToggleServer` as root, though). You can and should change it to `443` if you want HTTPS support.

Defaults to `8888`.

#### `server.compress_response`

Enables or disables gzip compression of the HTTP responses. Disable this option if you plan to apply compression later (on a reverse proxy) or if one of the clients you're using does not support HTTP gzip compression.

Defaults to `true`.

#### `server.https.cert_file`

Sets the path to the HTTPS certificate file. Specifying a certificate file effectively enables HTTPS support. You'll want to also set a [`server.https.key_file`](#serverhttpskey_file) and the [`server.port`](#serverport) to `443`.

Defaults to `null`.

#### `server.https.key_file`

Sets the path to the HTTPS key file.

Defaults to `null`.

#### `persist`

Groups options that control the persistence layer (the data storage engine).

#### `persist.driver`

Sets the persistence driver. It is given as a Python path to the driver class. Any extra fields under `persist` are supplied as parameters to the driver.

qToggleServer comes with the following drivers (although others may be provided via add-ons):

 * JSON file (`qtoggleserver.drivers.persist.JSONDriver`)
 
    Use a JSON flat file as persistence if you have a very small setup with few ports and that doesn't need to write persisted data too often.
 
    JSON driver accepts the following options:
    
     * `persist.file_path` - the path to the JSON file, defaults to `qtoggleserver-data.json`
     * `persist.pretty_format` - whether to format the JSON or not, defaults to whatever `debug` is set to
     * `persist.use_backup` - whether to use a backup file, defaults to `true`
 
 * Redis (`qtoggleserver.drivers.persist.RedisDriver`)
 
    Redis driver accepts the following options:
    
     * `persist.host` - the Redis server hostname, defaults to `127.0.0.1`
     * `persist.port` - the Redis server port, defaults to `6379`
     * `persist.db` - the Redis database number, defaults to `0`
     * `persist.samples_support` - enables samples support (used for [history](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#history)), defaults to `false` (use with care)
 
 * MongoDB (`qtoggleserver.drivers.persist.MongoDriver`)

    MongoDB driver accepts the following options:
    
     * `persist.host` - the MongoDB server hostname (could also be used for connection URL), defaults to `127.0.0.1`
     * `persist.port` - the MongoDB server port, defaults to `27017`
     * `persist.db` - the MongoDB database name, defaults to `qtoggleserver`

 * Postgres (`qtoggleserver.drivers.persist.PostgresDriver`)

    PostgreSQL driver accepts the following options:
    
     * `persist.host` - the Postgres server hostname (could also be used for connection URL), defaults to `127.0.0.1`
     * `persist.port` - the Postgres server port, defaults to `5432`
     * `persist.db` - the Postgres database name, defaults to `qtoggleserver`
     * `persist.username` - the username used for authentication, unset by default
     * `persist.password` - the password used for authentication, unset by default

Defaults to `qtoggleserver.drivers.persist.JSONDriver`.

#### `system`

Groups options that control the way qToggleServer interacts with the underlying OS.

#### `system.setup_mode_cmd`

Sets a command to be run to check whether the system is in *setup mode* or not. The command is expected to exit with code `0` if the system is in setup mode and a non-zero exit code otherwise.

Defaults to `null`, which disables setup mode functionality.

#### `system.date.set_cmd`

Sets a command to be run when date is updated via API. The command is expected to update the system date. The date will be passed to the command via the `QS_DATE` environment variable. The date format is indicated by [`system.date.set_format`](#systemdateset_format).

Defaults to `null`, which disables date support.

#### `system.date.set_format`

Sets the format of the date passed via `QS_DATE` environment variable to the command specified by [`system.date.set_cmd`](#systemdateset_cmd).

Defaults to `%Y-%m-%dT%H:%M:%SZ`.

#### `system.timezone.get_cmd`

Sets a command to be run to obtain the current system timezone. The command is expected to write the timezone name to standard output, in the following format:

    QS_TIMEZONE=<timezone_name>

Defaults to `null`, which disables timezone support.

#### `system.timezone.set_cmd`

Sets a command to be run when timezone is updated via API. The command is expected to update the system timezone. The timezone name will be passed to the command via the `QS_TIMEZONE` environment variable (e.g. `Europe/Berlin`).

Defaults to `null`, which disables timezone support.

#### `system.net.wifi.get_cmd`

Sets a command to be run to obtain the current Wi-Fi settings. The command is expected to write the settings to standard output, in the following format:

    QS_SSID=<ssid>
    QS_PSK=<psk>
    QS_BSSID=<bssid>
    QS_BSSID_CURRENT=<current_bssid>
    QS_RSSI_CURRENT=<current_rssi>

If field `QS_SSID` is empty, Wi-Fi connection is considered disabled.

Defaults to `null`, which disables Wi-Fi support.

#### `system.net.wifi.set_cmd`

Sets a command to be run when Wi-Fi settings are updated via API. The command is expected to update the Wi-FI settings. The settings will be passed to the command via the `QS_SSID`, `QS_PSK` and `QS_BSSID` environment variables.

If field `QS_SSID` is empty, Wi-Fi connection will be disabled.

Defaults to `null`, which disables Wi-Fi support.

#### `system.net.ip.get_cmd`

Sets a command to be run to obtain the current IP configuration. The command is expected to write the configuration to standard output, in the following format:

    QS_ADDRESS=<ip_addr>
    QS_NETMASK=<netmask_length>
    QS_GATEWAY=<gateway_addr>
    QS_DNS=<dns_server>
    QS_ADDRESS_CURRENT=<current_ip_addr>
    QS_NETMASK_CURRENT=<current_netmask_length>
    QS_GATEWAY_CURRENT=<current_gateway_addr>
    QS_DNS_CURRENT=<current_dns_server>

If any of `QS_ADDRESS`, `QS_NETMASK`, `QS_GATEWAY` and `QS_DNS` is empty, a dynamic (DHCP) IP configuration is assumed.

Defaults to `null`, which disables IP configuration support.

#### `system.net.ip.set_cmd`

Sets a command to be run when IP configuration is updated via API. The command is expected to update the IP configuration, passed to the command via the `QS_ADDRESS`, `QS_NETMASK`, `QS_GATEWAY` and `QS_DNS` environment variables.

If any of the variables is empty, a dynamic (DHCP) IP configuration is set.

Defaults to `null`, which disables IP configuration support.

#### `system.storage.path`

Sets the path on disk/flash that will be monitored for usage.

Defaults to `null`, which disables storage monitoring.

#### `system.temperature.get_cmd`

Sets a command to be run to obtain the current core temperature. The command is expected to write the configuration to standard output, in the following format:

    QS_VALUE=<temp_celsius>
    
Defaults to `null`, which disables reading temperature using a command.

#### `system.temperature.sensor_name`

Configures the sensor name to read the temperature from, as indicated by `/sys/class/hwmon/hwmon*/name`.

Defaults to `null`, which disables temperature reading from sensors exposed by `/sys/class/hwmon`.

#### `system.temperature.sensor_index`

Configures the sensor number to read the temperature from, as indicated by `/sys/class/hwmon/hwmon*/temp*_input`. Sensor index starts at `0`, while `temp*_input` file starts at `1`.

Defaults to `0`.

#### `system.temperature.min`

Sets the minimum possible temperature. If `null`, disables minimum limit.

Defaults to `0`.

#### `system.temperature.max`

Sets the maximum possible temperature.

Defaults to `100`. If `null`, disables maximum limit.

#### `system.battery.get_cmd`

Sets a command to be run to obtain the current battery state of charge. The command is expected to write the configuration to standard output, in the following format:

    QS_LEVEL=<soc_percent>
    
Defaults to `null`, which disables reading temperature using a command.

#### `system.fwupdate`

Controls the firmware update support.

#### `system.fwupdate.driver`

Sets the firmware update driver. It is given as a Python path to the driver class. Any extra fields under `persist` are supplied as parameters to the driver.

Defaults to `null`, which disables firmware updating.

#### `frontend`

Groups options that control the web app frontend (user interface).

#### `frontend.enabled`

Enables or disables the frontend. You shouldn't disable the frontend unless you're planning on using qToggleServer only via API.

Defaults to `true`.

#### `frontend.debug`

Enables frontend debug mode. You shouldn't enable this unless you're doing frontend development and you're running an unpacked (development) variant of the frontend.

Defaults to `false`.

#### `frontend.static_url`

Indicates the URL (prefix) where the static files are found. By default, value is automatically set internally to a path relative to the frontend URL.

Change this setting if you serve the entire frontend at a separate URL (such as a CDN server).

Defaults to `null`.

#### `frontend.display_name`

Configures the display name used by the frontend (including the PWA manifest file).

Defaults to `"qToggleServer"`.

#### `frontend.display_short_name`

Configures the optional short version of the display name used by the frontend (including the PWA manifest file).

Defaults to `null`.

#### `frontend.description`

Configures the description used by the frontend (including the PWA manifest file).

Defaults to `"An application to control qToggleServer"`.

#### `slaves`

Groups options that control the [master/slave](https://github.com/qtoggle/docs/wiki/Master-Slave-Operation-1.0) operating mode.

#### `slaves.enabled`

Enables or disables the master/slave operating mode. You could disable this if you're not using qToggleServer as a master for other slaves, but rather as a simple device exposing only its peripherals.

Defaults to `true`.

#### `slaves.timeout`

Sets the timeout, in seconds, to use when communicating with slave devices via regular API calls. Increase this value if you have a slow network or your slave devices take a large amount of time to prepare the API responses.

Defaults to `10`.

#### `slaves.long_timeout`

Sets the timeout, in seconds, to use when communicating with slave devices via API calls that are known to take a relatively longer time.

Defaults to `60`.

#### `slaves.keepalive`

Sets the timeout, in seconds, to use when [listening](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#listening) for slave device notifications. Lower values offer a better offline detection time but increase the unnecessary traffic, especially when dealing with many slave devices.

Defaults to `10`.

#### `slaves.retry_interval`

Sets the interval, in seconds, at which a failed API call to slave devices is retried.

Defaults to `5`.

#### `slaves.retry_count`

Sets the maximum number of API call retries to slave devices before the API call is considered failed.

Defaults to `5`.

#### `slaves.discover`

Configures the slave device discovery mechanism.

#### `slaves.discover.request_timeout`

Sets the timeout when querying potential slave devices via API requests.

Defaults to `5`.

#### `slaves.discover.dhcp_timeout`

Sets the timeout when waiting for a DHCP reply for the local network's DHCP server.

Defaults to `10`.

#### `slaves.discover.dhcp_interface`

Configures the interface for DHCP requests. By default, the interface corresponding to default route (gateway) is used.

Defaults to `null`.

#### `slaves.discover.ap`

Configures the access point used to discover slave devices.

#### `slaves.discover.ap.interface`

Sets the network interface to use for AP. AP discover mechanism is disabled When set to `null`.

Defaults to `null`.

#### `slaves.discover.ap.interface_cmd`

Sets a command to be run to obtain the AP interface. This option will be used only if `slaves.discover.ap.interface` is `null`. The command is expected to write the AP interface name to standard output, in the following format:

    QS_INTERFACE=<name>

Defaults to `null`.

#### `slaves.discover.ap.ssid`

Sets the AP's SSID. Don't change this unless you're customizing your slave devices as well.

Defaults to `qToggleSetup`.

#### `slaves.discover.ap.psk`

Sets the AP's PSK. Don't change this unless you're customizing your slave devices as well.

Defaults to `null`.

#### `slaves.discover.ap.own_ip`

Configures the IP of the hub used for the temporary discovery network. You normally don't need to change this.

Defaults to `"192.168.43.1"`.

#### `slaves.discover.ap.mask_len`

Configures the network mask length used for the temporary discovery network. You normally don't need to change this.

Defaults to `24`.

#### `slaves.discover.ap.start_ip`

Configures the start IP of the DHCP range used for the temporary discovery network. You normally don't need to change this.

Defaults to `"192.168.43.250"`.

#### `slaves.discover.ap.stop_ip`

Configures the stop IP of the DHCP range used for the temporary discovery network. You normally don't need to change this.

Defaults to `"192.168.43.250"`.

#### `slaves.discover.ap.hostapd_binary`

Sets the full path to the `hostapd` binary. By default, it is automatically detected from `PATH`.

Defaults to `null`.

#### `slaves.discover.ap.hostapd_cli_binary`

Sets the full path to the `hostapd_cli` binary. By default, it is automatically detected from `PATH`.

Defaults to `null`.

#### `slaves.discover.ap.hostapd_log`

Sets the location of the `hostapd` log file.

Defaults to `"/tmp/hostapd.log"`.

#### `slaves.discover.ap.dnsmasq_binary`

Sets the full path to the `dnsmasq` binary. By default, it is automatically detected from `PATH`.

Defaults to `null`.

#### `slaves.discover.ap.dnsmasq_log`

Sets the location of the `dnsmasq` log file.

Defaults to `"/tmp/dnsmasq.log"`.

#### `slaves.discover.ap.finish_timeout`

Determines for how long the discovery AP will be kept up, in seconds.

Defaults to `300`.

#### `webhooks`

Groups options that control the [webhooks](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#webhooks) functionality.

*This functionality is currently not implemented in qToggleServer*.

#### `webhooks.enabled`

Enables or disables the webhooks functionality.

Defaults to `false`.

#### `reverse`

Groups options that control the [reverse API calls](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.2#the-reverse-api-calls-mechanism) mechanism.

*This functionality is currently not implemented in qToggleServer*.

#### `reverse.enabled`

Enables or disables the reverse API calls mechanism.

Defaults to `false`.

#### `reverse.retry_interval`

Sets the interval, in seconds, at which a reverse session is reopened in case of an error.

Defaults to `5`.

#### `event_handlers`

This is a list of dictionaries containing event handlers to be added to the qToggleServer events system.

Each dictionary contains at least one mandatory option named `driver`, representing the Python path to the event handler class. The rest of the options are passed as arguments to the class constructor.

Defaults to `[]`.

#### `peripherals`

This is a list of dictionaries containing peripherals to be added to qToggleServer. Keep in mind that these are _static_ peripherals (can't be altered/removed from UI) and that peripherals are normally added via UI or API calls.

Each dictionary contains at least one mandatory option named `driver`, representing the Python path to the peripheral class. The rest of the options are passed as arguments to the class constructor.

Defaults to `[]`.

#### `ports`

This is a list of dictionaries containing ports to be added to qToggleServer.

Each dictionary contains at least one mandatory option named `driver`, representing the Python path to the port class. The rest of the options are passed as arguments to the class constructor.

Defaults to `[]`.

#### `port_mappings`

This is a dictionary that allows assigning ports a different identifier than their original one. For example, a port named `gpio13` can be mapped to `kitchen_light` using:

    port_mappings = {
        gpio13 = kitchen_light
    }

#### `metadata`

This is a list of dictionaries containing metadata entries to be added to qToggleServer.

Each dictionary contains at least one mandatory option called `name`, representing the dotted name of the metadata entry (e.g. `my_meta.sub.key`) and one of the following:

 * `value` - the actual value of the metadata (can be any data type)
 * `cmd` - a command used to obtain the value; the expected output is:

       QS_VALUE=<value>

If a `cmd` is specified, option `sensitive` set to `true` can be used to prevent writing sensitive values to log.

Defaults to `[]`.
