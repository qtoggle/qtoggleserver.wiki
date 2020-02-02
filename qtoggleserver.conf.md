## About

qToggleServer is normally started (indirectly, though) with the following:

    qtoggleserver -c /path/to/qtoggleserver.conf

The `qtoggleserver.conf` file represents the main configuration of qToggleServer, although many other options are managed via the web app.


## File Format

The most common configuration file formats these days are either YAML, JSON or TOML (like `.ini` files). `qtoggleserver.conf` uses [HOCON](https://en.wikipedia.org/wiki/HOCON) which could be seen as a very relaxed cousin of JSON.

You can basically write JSON in your configuration file but you can omit commas (`,`) and quotation marks (`"`); you can also use the equal sign (`=`) instead of colon `(:)` for property name - value separators.