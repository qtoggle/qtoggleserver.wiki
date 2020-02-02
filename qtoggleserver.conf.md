* [About](#about)
* [File Format](#file-format)
* [Available Options](#available-options)

---


## About

qToggleServer is normally started (indirectly, though) with the following:

    qtoggleserver -c /path/to/qtoggleserver.conf

The `qtoggleserver.conf` file represents the main configuration of qToggleServer, although many other options are managed via the web app.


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

Groups options that control the functionality of qToggleServer's core, mostly dealing with [qToggle API](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0) tweakable parameters.

#### `core.tick_interval`

Indicates how often to poll the registered ports, reading their values and updating associated expressions. It is specified as a number of milliseconds. Don't change this option unless you know what you're doing.

Defaults to `50`

#### `core.event_queue_size`

Sets the maximum number of events that can be kept in a session queue. Increase this number if your setup generates a large bursts of events.

Defaults to `256`

#### `core.max_client_time_skew`

Sets the maximum accepted difference between a client's time and own time, when performing authentication. It is specified as a number of seconds. Only change this option if you know your clients can't keep a synchronized real/date time.

Defaults to `300`

#### `core.listen_support`

Enables or disables [listening](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0#listening) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.sequences_support`

Enables or disables [sequences](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0#post-portsidsequence) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.ssl_support`

Enables or disables [HTTPS (SSL/TLS)](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0#https) support. You probably don't want to disable this option.

Defaults to `true`.

#### `core.virtual_ports`

Sets the maximum number of [virtual ports](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0#virtual-ports). Setting this to `0` effectively disables virtual ports. Increase this value if the default value simply isn't enough for your setup.

Defaults to `1024`.
