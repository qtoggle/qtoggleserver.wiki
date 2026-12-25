
* [What Is A Peripheral](#what-is-a-peripheral)
* [What Are Peripheral Drivers?](#what-are-peripheral-drivers)
* [Location On Disk](#location-on-disk)
* [Installing And Using Peripheral Drivers](#installing-and-using-peripheral-drivers)
    * [Adding A Peripheral](#adding-a-peripheral)
    * [The Name](#the-name)
    * [Duplicating](#duplicating)
    * [Passwords](#passwords)
    * [Editing As JSON](#editing-as-json)
    * [Drivers That Are Not In The List](#drivers-that-are-not-in-the-list)
* [Writing Peripheral Drivers](#writing-peripheral-drivers)

---


## What Is A Peripheral

The [qToggle API](https://github.com/qtoggle/docs/wiki/API-Specifications) allows a device to expose *ports*. These ports are usually ways to communicate with peripherals physically or logically attached to the device.

While a GPIO pin may be represented by a single boolean port, a Bluetooth thermostat or a 1-wire temperature & humidity sensor may require multiple ports to represent their state. These multiple ports must be managed together since they share way they communicate with the peripheral.

qToggleServer introduces the concept of *peripheral* to make it easier to manage multiple ports corresponding to the same peripheral.


## What Are Peripheral Drivers?

A peripheral driver creates one ore more ports that correspond to the same peripheral and that will be exposed by the server. Peripheral drivers indicate:

 * the name of the peripheral, normally supplied by the user, which becomes part of the ids of exposed ports
 * the exposed ports, similarly to a [[port driver|Port-Drivers]]
 * what actually happens when values are written to or read from ports

For example, [qtoggleserver-paradox](https://github.com/qtoggle/qtoggleserver-paradox) provides a driver that will create ports for indicated areas & zones of a Paradox alarm installation.


## Location On Disk

Peripheral drivers provided by qToggleServer are found in the `qtoggleserver/drivers/peripherals` package.

External peripheral drivers may be provided by [add-ons](Add-ons), shipped via Python packages that usually go into your Python virtual environment or directly into your system's Python site packages path.

User-provided drivers can be placed in any folder covered by the Python interpreter path. The `PYTHONPATH` environment variable can be adjusted to include custom paths.


## Installing And Using Peripheral Drivers

Most peripheral drivers come in the form of an [add-on](Add-ons). Once you have [installed the add-on](Add-ons#installation), its drivers show up in the web app.

### Adding A Peripheral

1. Open _Peripherals_ and choose _Add Peripheral_.
2. Pick the driver. You can search the list by name.
3. Fill in the form. Each driver has its own fields, with a short description where it helps. Fields marked with `*` are mandatory. The others show their default value for as long as you leave them empty.
4. Choose _Add_.

The ports of the peripheral show up in the _Ports_ section.

### The Name

The _Name_ is optional. It becomes the id of the peripheral, and the prefix of its ports: the port `temperature` of a peripheral called `boiler` is `boiler.temperature`. Give each peripheral a name if you have more than one with the same driver, so that their ports don't clash.

If you change the name later, the ids of its ports change too. Their settings are kept, but their history is lost, and expressions and dashboards that use the old ids must be updated by hand.

The _Display Name_ is only a label. You can change it at any time.

### Duplicating

_Duplicate Peripheral_, in the ⋮ menu of a peripheral, opens the form for adding with the same settings. Change what is different, then choose _Add_. Passwords are copied too. The settings of its ports are not.

A name can be used only once, and so can the id of a port. If the copy clashes with something, an error tells you what to change.

### Passwords

Once saved, a password is never shown again; the field only tells that there is one. It stays the same until you type a new one.

### Editing As JSON

The _Form | JSON_ switch shows the whole peripheral as one JSON text. Both views follow each other. This is useful for trying an example from the documentation of an add-on: paste it into the JSON view, then go back to the form.

Saved passwords show as `"set"` in the JSON. Leave them like that to keep them. When you paste the JSON of another peripheral, type the actual passwords instead.

### Drivers That Are Not In The List

Pick _Custom_ to use a driver that is not in the list, such as one of your own. Type the full path of its class, such as `mypackage.MyPeripheral`. You may have to write its parameters as JSON.


## Writing Peripheral Drivers

If you haven't found an add-on that offers the functionality you need and you're interested in writing one yourself, start off by reading the [[Writing Peripheral Drivers]] page.
