
 * [About](#about)
 * [Usage](#usage)
     * [Event Types](#event-types)
     * [Port Values](#port-values)
     * [Port Attributes](#port-attributes)
     * [Device Attributes](#device-attributes)
     * [Slave Device Attributes](#slave-device-attributes)
     * [General Expression](#general-expression)

---


## About

Event handlers are used by [[add-ons]] to apply filters to events before processing them. Please refer to the documentation of respective add-ons to actually make use of event handlers - **you cannot use event handlers** directly. This page offers details on configuring the filtering part of add-ons that make use of event handlers.


## Usage

In your [[qtoggleserver.conf]], the add-on should be present in the `event_handlers` configuration section. To specify filtering, simply add the `filter` parameter to the event handler parameters:

##### `qtoggleserver.conf:`
``` ini
...
event_handlers = [
    ...
    {
        ...
        filter = {
            # here go your filtering rules
        }
        ...
    }
    ...
]
...
```

### Event Types

To process only events of a certain type, use `type = "<event-type>"`. Following example will process only events of type `value-change`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    type = "value-change"
    ...
}
...
```

You can also specify a list of accepted event types:

##### `qtoggleserver.conf:`
``` ini
filter = {
    type = ["value-change", "port-update"]
    ...
}
...
```

### Port Values

To process only port events that occur on a port having a certain value, use `port_value = <value>`. Following example will process only events on ports having value `true`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_value = true
    ...
}
...
```

Use `port_value = null` to process only events on ports whose value is unavailable.

You can also specify a list of accepted values:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_value = [1, 2]
    ...
}
...
```

You can even set it to an [expression](https://github.com/qtoggle/docs/wiki/Expressions). Following example will process only events on ports having value equal to ten times the value of `vport1`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_value = "MUL($vport1, 10)"
    ...
}
...
```

The expression's result is compared with the value the event carries. Inside the expression, port values are the ports' last values when the event is handled (see below).

If you want to handle events that occur on a port value transition, use `port_value_transition = [<from_value>, <to_value>]`. Following example will process only events on ports whose value has just become `true`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_value_transition = [false, true]
    ...
}
...
```

To react on transitions _from any_ or _to any_ value, simply use `any`, e.g. `port_value_transition = [any, 10]`

### Port Attributes

To process only port events that occur on a port having a certain attribute, use `port_<attribute> = <value>`. Following example will process only events on writable ports:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_writable = true
    ...
}
...
```

Use `null` as the value (e.g. `port_unit = null`) to process only events on ports that don't have that attribute.

You can also specify a list of accepted values. Following example will process only events on ports with id `"bedroom_temperature"` or `"kitchen_temperature"`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_id = ["bedroom_temperature", "kitchen_temperature"]
    ...
}
...
```

If you want to handle events that occur on a port attribute transition, use `port_<attribute>_transition = [<from_value>, <to_value>]`. Following example will process only events on ports that have just been enabled:

##### `qtoggleserver.conf:`
``` ini
filter = {
    port_enabled_transition = [false, true]
    ...
}
...
```

To react on transitions _from any_ or _to any_ attribute value, simply use `any`, e.g. `port_enabled_transition = [any, true]`

A transition filter only matches the event that reports the change. `port_value_transition` matches `value-change` events. `port_<attribute>_transition` matches `port-update` and `port-add` events. All other events are rejected. So a filter that combines a value transition with an attribute transition matches no event at all.

### Device Attributes

To process only device events that occur on a device having a certain attribute, use `device_<attribute> = <value>`. Following example will process only events on device when its battery is low:

##### `qtoggleserver.conf:`
``` ini
filter = {
    device_low_battery = true
    ...
}
...
```

Use `null` as the value to process only events on device when it doesn't have that attribute.

You can also specify a list of accepted values. Following example will process only events when device's IP address is one of the given values:

##### `qtoggleserver.conf:`
``` ini
filter = {
    device_ip_address = ["192.168.0.5", "192.168.0.6"]
    ...
}
...
```

If you want to handle events that occur on a device attribute transition, use `device_<attribute>_transition = [<from_value>, <to_value>]`. Following example will process only events on device when its battery becomes low:

##### `qtoggleserver.conf:`
``` ini
filter = {
    device_low_battery_transition = [false, true]
    ...
}
...
```

To react on transitions _from any_ or _to any_ attribute value, simply use `any`, e.g. `device_low_battery_transition = [any, true]`

### Slave Device Attributes

To process only slave device events that occur on a device having a certain attribute, use `slave_<attribute> = <value>`. Following example will process only events on online devices:

##### `qtoggleserver.conf:`
``` ini
filter = {
    slave_online = true
    ...
}
...
```

Use `null` as the value to process only events on slave devices that don't have that attribute.

You can also specify a list of accepted values. Following example will process only events on devices with name `"bedroom_light"` or `"kitchen_ight"`:

##### `qtoggleserver.conf:`
``` ini
filter = {
    slave_name = ["bedroom_light", "kitchen_light"]
    ...
}
...
```

If you want to handle events that occur on a slave device attribute transition, use `slave_<attribute>_transition = [<from_value>, <to_value>]`. Following example will process only events on slave devices that have just been enabled:

##### `qtoggleserver.conf:`
``` ini
filter = {
    slave_enabled_transition = [false, true]
    ...
}
...
```

To react on transitions _from any_ or _to any_ attribute value, simply use `any`, e.g. `slave_enabled_transition = [any, true]`

### General Expression

To process only events that satisfy an arbitrary [expression](https://github.com/qtoggle/docs/wiki/Expressions), use `expression = "<expression>"`. The expression is evaluated each time an event is received, and the event is accepted only if the expression evaluates to a truthy value. Following example will process only events when port `sensor1` has a value greater than 50:

##### `qtoggleserver.conf:`
``` ini
filter = {
    expression = "GT($sensor1, 50)"
    ...
}
...
```

You can combine `expression` with any other filter keys. The event must satisfy all conditions to be accepted.

Port, device and slave device filters only accept events about their kind of object. So a filter that combines, say, `port_<attribute>` and `device_<attribute>` keys matches no event at all. `type` and `expression` alone accept events of any kind.

For port events, the attributes of the event's port (e.g. `$sensor1:unit`) are the ones the event carries, which may differ from the port's current attributes by the time the event is handled.

Port values in expressions (e.g. `$sensor1`) are the ports' last values when the event is handled, just like in port value expressions. This includes the event's own port. Its value may differ from the one the event carries, e.g. when the port has changed again since, or when a write to it is still pending. To filter on the value the event carries, use `port_value`, or `$sensor1?` in the expression: for the event's own port, it gives the value the event carries. `$sensor1!` is always the port's last written value, since events don't carry written values.
