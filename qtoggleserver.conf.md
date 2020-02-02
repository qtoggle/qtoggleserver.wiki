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