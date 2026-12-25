* [About](#about)
* [Adding An Event Handler](#adding-an-event-handler)
    * [Turning It Off](#turning-it-off)
    * [Duplicating](#duplicating)
    * [Passwords](#passwords)
    * [Editing As JSON](#editing-as-json)
    * [Drivers That Are Not In The List](#drivers-that-are-not-in-the-list)
* [Filters](#filters)
    * [Event Types](#event-types)
    * [Ports](#ports)
    * [Port Values](#port-values)
    * [Port Attributes](#port-attributes)
    * [This Device](#this-device)
    * [Slave Devices](#slave-devices)
    * [Expressions](#expressions)
    * [Values In Expressions](#values-in-expressions)
* [Writing Event Handlers](#writing-event-handlers)

---


## About

An event handler reacts to what happens on your device. For example, it sends a notification to your phone when a smoke sensor goes off, or publishes the values of your ports to an MQTT broker.

What a handler does depends on its driver. Drivers come with [[add-ons]], such as [qtoggleserver-pushover](https://github.com/qtoggle/qtoggleserver-pushover) and [qtoggleserver-mqtt](https://github.com/qtoggle/qtoggleserver-mqtt). Once you have [installed the add-on](Add-ons#installation), its drivers show up in the web app.


## Adding An Event Handler

1. Open _Event Handlers_ and choose _Add Event Handler_. Only administrators see this section.
2. Pick the driver. You can search the list by name.
3. Fill in the form. Each driver has its own fields, with a short description where it helps. Fields marked with `*` are mandatory.
4. Turn on the _Filter_ and choose the events to handle, as shown [below](#filters). Without a filter, the handler reacts to all events.
5. Choose _Add_. The handler starts working right away.

The _ID_ tells the handler apart, for example in the logs. Leave it empty to get a random one. It can't change later. The _Display Name_ is only a label, which you can change at any time.

If your driver sends messages, see [[Template Notifications]] for how to write your own.

### Turning It Off

Use the _Enabled_ switch to turn a handler off without losing its settings. A handler that is off gets no events and closes its connections.

### Duplicating

_Duplicate Event Handler_, in the ⋮ menu of a handler, opens the form for adding with the same settings. Change what is different, such as the port, then choose _Add_. Passwords are copied too.

### Passwords

Once saved, a password or a key is never shown again; the field only tells that there is one. It stays the same until you type a new one.

### Editing As JSON

The _Form | JSON_ switch shows the whole handler as one JSON text. Both views follow each other. Saved passwords show as `"set"` in the JSON. Leave them like that to keep them.

### Drivers That Are Not In The List

Pick _Custom_ to use a driver that is not in the list, such as one of your own. Type the full path of its class, such as `mypackage.MyEventHandler`. You may have to write its parameters as JSON.


## Filters

The filter tells which events a handler reacts to. An event must meet all the conditions that you set.

The examples below are in JSON, as you see them in the JSON view, under `params`. Each field has the same name in the form. This one handles the events of a door sensor when it opens:

``` json
"filter": {
    "type": "value-change",
    "port": {
        "id": "door_sensor",
        "value": true
    }
}
```

Many fields take either one value or a list of accepted ones. In the form, choose _Several_ for a list.

### Event Types

`type` (_Event Types_) is one of the following, or a list of them:

| Type | Name in the form | When |
|---|---|---|
| `value-change` | Port Value Change | The value of a port has changed |
| `port-update` | Port Update | An attribute of a port has changed |
| `port-add` | Port Add | A port has been added |
| `port-remove` | Port Remove | A port has been removed |
| `device-update` | Device Update | An attribute of this device has changed |
| `full-update` | Full Update | Many things have changed at once, such as after restoring a backup |
| `slave-device-update` | Slave Device Update | A slave device has changed, for example it has gone offline |
| `slave-device-add` | Slave Device Add | A slave device has been added |
| `slave-device-remove` | Slave Device Remove | A slave device has been removed |

``` json
"filter": {"type": ["port-add", "port-remove"]}
```

### Ports

Turn on `port` to handle only events about ports. Give the `id` of a port, or a list of them:

``` json
"filter": {"port": {"id": ["bedroom_temperature", "kitchen_temperature"]}}
```

In the form, you can pick the ports or type their ids, also for ports that don't exist yet.

### Port Values

`value` is the value that the port must have, or a list of them:

``` json
"filter": {"port": {"id": "fan_speed", "value": [1, 2]}}
```

Use `null` for a value that is not available. It shows as _None_ in the form.

`value_transition` is the change that the value must have gone through. Leave out `from` or `to` to accept any value there. This one accepts a port that has just become `true`:

``` json
"filter": {"port": {"id": "door_sensor", "value_transition": {"from": false, "to": true}}}
```

`value_expression` is an [expression](https://github.com/qtoggle/docs/wiki/Expressions) that must give the same value as that of the port. This one accepts a value that is ten times that of `vport1`:

``` json
"filter": {"port": {"value_expression": "MUL($vport1, 10)"}}
```

### Port Attributes

`attrs` holds the values that attributes must have, by the name of the attribute. Each is a value or a list of them, and `null` stands for an attribute that the port doesn't have. This one accepts events about all writable ports that are tagged as lights:

``` json
"filter": {"port": {"attrs": {"writable": true, "tag": ["light", "lamp"]}}}
```

`attr_transitions` holds the changes that attributes must have gone through, in the same way as `value_transition`. This one accepts ports that have just been enabled:

``` json
"filter": {"port": {"attr_transitions": {"enabled": {"to": true}}}}
```

A transition is only accepted with the event that reports the change: `value-change` for the value, and `port-update` or `port-add` for attributes. So a filter with both kinds of transitions accepts nothing.

### This Device

Turn on `device` to handle only events about this device. It takes `attrs` and `attr_transitions`, like ports. This one accepts the event of a battery that becomes low:

``` json
"filter": {"device": {"attr_transitions": {"low_battery": {"from": false, "to": true}}}}
```

### Slave Devices

Turn on `slave` to handle only events about slave devices. Besides `attrs` and `attr_transitions`, it takes the `name` of a device, or a list of them. This one accepts a device that goes offline:

``` json
"filter": {"slave": {"name": "garage", "attr_transitions": {"online": {"from": true, "to": false}}}}
```

Events about the ports of a slave device are not about the device itself. Use `port` for them.

An event is about one thing only. So a filter that combines `port`, `device` and `slave` accepts nothing.

### Expressions

`expression` is an [expression](https://github.com/qtoggle/docs/wiki/Expressions) that must be true when the event is handled. It may use any ports, not only the one of the event. This one handles an event only while somebody is home:

``` json
"filter": {
    "port": {"id": "door_sensor", "value": true},
    "expression": "$somebody_home"
}
```

### Values In Expressions

Port values, such as `$sensor1`, are the last values of the ports when the event is handled. This includes the port of the event. Its value may differ from the one in the event, for example when it has changed again since then.

To use the value in the event, choose `value` in the filter, or write `$sensor1?` in the expression. `$sensor1!` is always the last written value, since events don't tell about written values.

The attributes of the event's port, such as `$sensor1:unit`, are the ones in the event.


## Writing Event Handlers

If you haven't found an add-on that does what you need, and you want to write a driver yourself, start with the [[Writing Event Handlers]] page.
