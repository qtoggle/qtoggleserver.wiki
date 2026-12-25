* [About](#about)
* [Usage](#usage)
    * [One Template For All Messages](#one-template-for-all-messages)
    * [Templates By Event Type](#templates-by-event-type)
    * [Skipping The Startup](#skipping-the-startup)
* [Template Context](#template-context)

---

## About

Some [[event handlers]] send messages, such as notifications to your phone. The text of a message comes from a template, which is rendered by [Jinja2](https://jinja.palletsprojects.com/).

There are default templates for all types of events, so you only need your own if you want other messages. Which events lead to a message is up to the [filter](Event-Handlers#filters).


## Usage

The following fields are in the form of each event handler that uses templates.

### One Template For All Messages

_Template_ is the template of all messages. It's either a text, or a title and a body:

``` json
"template": {
    "title": "An event on {{port.get_pretty_name()}}",
    "body": "Something has happened to port {{port.get_pretty_name()}}."
}
```

A text alone becomes the title:

``` json
"template": "{{port.get_pretty_name()}} is on"
```

Some drivers, such as the one for MQTT, only take a text.

### Templates By Event Type

_Templates by Event Type_ has a template for each type of event that you choose. The other types keep their default ones. It's ignored if there is a template for all messages.

``` json
"templates": {
    "value-change": {
        "title": "{{port.get_pretty_name()}} is now {{port.get_pretty_value(new_value)}}",
        "body": "It was {{port.get_pretty_value(old_value)}}."
    },
    "port-remove": "{{port.get_pretty_name()}} is gone",
    "port-add": null
}
```

With `null` (_None_ in the form), there's no message for that type of event.

### Skipping The Startup

When the server starts, many ports change at once. With _Skip Startup_, events are ignored until the server is ready, which is the default. With a number, they're ignored also until that many seconds have passed since the server started.


## Template Context

When rendering templates, all templates receive the following common context variables:

 * `event` - the event object that was triggered
 * `type` - the event type, as string (e.g. `value-change`)
 * `timestamp` - the Unix timestamp of the event
 * `moment` - the event moment, as datetime object
 * `pretty_moment` - the formatted event moment, as string
 * `public_url` - the value of the public URL setting
 * `device_attrs` - a dictionary with current device attributes, including slave device attributes using
   `<slave_name>:<attr_name>` keys (e.g. `second_device:uptime`)
 * `port_attrs` - a dictionary indexed by port id, containing current attributes of each port; for port events, the
   event's port has the attributes the event carries
 * `port_values` - a dictionary indexed by port id, containing the last value of each port, as `$port_id` gives it
   in expressions
 * `port_read_values` - a dictionary indexed by port id, containing the last read value of each port; for port
   events, the event's port has the value the event carries
 * `port_written_values` - a dictionary indexed by port id, containing the last written value of each port
 * `metadata` - a dictionary with all the metadata catalog entries

Password hashes are left out of all attribute dictionaries. Sensitive attributes, such as `wifi_key`, only tell whether
they are set.

Depending on the event type, other variables are available via the template context:

#### Context For `value-change` Events

 * `port` - the port object whose value has changed
 * `old_value` - the port's last read value before the read that changed it
 * `new_value` - the port's last read value after the read that changed it
 * `attrs` - a dictionary with current port attributes

#### Context For `port-update` Events

 * `port` - the port object that has been updated
 * `old_attrs` - a dictionary with the previous port attributes
 * `new_attrs` - a dictionary with the new port attributes
 * `changed_attrs` - a dictionary with changed attributes, each element being a pair of (old, new) attribute value
 * `added_attrs` - a dictionary with newly added attributes
 * `removed_attrs` - a dictionary with removed attributes
 * `value` - the port's last read value when the event was triggered

#### Context For `port-add` Events

 * `port` - the port object that has been added
 * `attrs` - a dictionary with current port attributes
 * `value` - the port's last read value when the event was triggered

#### Context For `port-remove` Events

 * `port` - the port object that has been removed
 * `attrs` - a dictionary with last known port attributes
 * `value` - the port's last read value

The removed port is still present in `port_values`, `port_read_values`, `port_written_values` and `port_attrs`.

#### Context For `device-update` Events

 * `device` - the device object
 * `old_attrs` - a dictionary with the previous device attributes
 * `new_attrs` - a dictionary with the new device attributes
 * `changed_attrs` - a dictionary with changed attributes, each element being a pair of (old, new) attribute value
 * `added_attrs` - a dictionary with newly added attributes
 * `removed_attrs` - a dictionary with removed attributes

#### Context For `full-update` Events

#### Context For `slave-device-update` Events

 * `slave` - the slave object that has been updated
 * `old_attrs` - a dictionary with the previous slave attributes
 * `new_attrs` - a dictionary with the new slave attributes
 * `changed_attrs` - a dictionary with changed attributes, each element being a pair of (old, new) attribute value
 * `added_attrs` - a dictionary with newly added attributes
 * `removed_attrs` - a dictionary with removed attributes

#### Context For `slave-device-add` Events

 * `slave` - the slave object that has been added
 * `attrs` - a dictionary with current slave attributes

#### Context For `slave-device-remove` Events

 * `slave` - the slave object that has been removed
 * `attrs` - a dictionary with last known slave attributes
