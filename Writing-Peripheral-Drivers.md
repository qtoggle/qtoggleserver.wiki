
* [What Is A Peripheral](#what-is-a-peripheral)
* [A Complete Peripheral Driver](#a-complete-peripheral-driver)
    * [Peripheral Class](#peripheral-class)
    * [Temperature Port Class](#temperature-port-class)
    * [Humidity Port Class](#humidity-port-class)
    * [Base Peripheral Port Class](#base-peripheral-port-class)
    * [Extra Parameters](#extra-parameters)
    * [Custom Port IDs](#custom-port-ids)
    * [Logging](#logging)
    * [Exceptions](#exceptions)
    * [Handling Events](#handling-events)
    * [Blocking Code](#blocking-code)
    * [Full Example](#full-example)
* [Peripheral Libraries](#peripheral-libraries)
    * [Polled Peripherals](#polled-peripherals)
    * [OneWire](#onewire)
    * [Bluetooth Low Energy](#bluetooth-low-energy)
* [Further Reading](#further-reading)

---


## What Is A Peripheral

The [qToggle API](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.0) allows a device to expose *ports*. These ports are often ways to communicate with peripherals physically or logically attached to the device.

While a GPIO pin may be represented by a single boolean port, a Bluetooth thermostat or a 1-wire temperature & humidity sensor may require multiple ports to represent their state. These multiple ports must be managed together since they share way they communicate with the peripheral.

To make it easier to manage multiple ports corresponding to the same peripheral, qToggleServer offers the [`peripheral`](https://github.com/qtoggle/qtoggleserver/blob/master/qtoggleserver/lib/peripheral.py) module.


## A Complete Peripheral Driver

Let's assume we have a temperature and humidity sensor attached to the device via a simple UART serial port. For the sake of simplicty, let's also assume that it speaks a very simple text protocol: it expects the ASCII text `GET\n` and in response, it sends comma-separated temperature and humidity values, such as `22.5,73\n`. Let's name our peripheral *SerialTH*.

### Peripheral Class

Our driver will live in a module called `serialth.py` and we're going to use the `pyserial` Python library to communicate with our peripheral. Here's how our peripheral class would look like:

##### `serialth.py:`
``` python
import serial
import time

from qtoggleserver.lib.peripheral import Peripheral


class SerialTH(Peripheral):
    BAUD_RATE = 9600
    TIMEOUT = 0.1       # In seconds
    QUERY_INTERVAL = 5  # In seconds

    def __init__(self, address, name):
        # Open serial port
        self._serial = serial.Serial(address, self.BAUD_RATE, timeout=self.TIMEOUT)

        # Remember last queried values
        self._last_query_time = 0
        self._last_values = (None, None)

        super().__init__(address, name)

    def query(self):
        # Send the request
        self._serial.write(b'GET')
        
        # Wait for response up to timeout seconds
        data = self._serial.readline()

        parts = data.split(b',')
        if len(parts) != 2:
            return None, None
        
        return float(parts[0]), int(parts[1])
    
    def get_values(self):
        now = time.time()
        if now - self._last_query_time > self.QUERY_INTERVAL:
            self._last_values = self.query()
            self._last_query_time = now
        
        return self._last_values

```

Each peripheral instance has an `address`. The `address` attribute is a string, but its significance and format are specific to each peripheral class. However, it must uniquely identify the actual peripheral we're talking to. In our case, using the serial port path as address seems apropriate, since we can't have more than one peripheral attached to a UART serial port.

Peripherals also have a `name`. Names are normally given by the user of your driver (e.g. `kitchen_thermometer`) and will be used later, when building associated port ids.

We define a `query` method that offers a very simple implementation of the above text protocol. It returns a tuple with (temperature, humidity) pair. The `get_values` method ensures values are queried at every 5 seconds.

### Temperature Port Class

The peripheral class above does nothing by itself. We have to define port classes (basically particular types of [[port drivers|Writing-Port-Drivers]]) that will actually help us expose our peripheral ports. Let's define a temperature port:

##### `serialth.py:`
``` python
...
from qtoggleserver.lib.peripheral import Peripheral, PeripheralPort
...

class Temperature(PeripheralPort):
    PERIPHERAL_CLASS = SerialTH
    
    TYPE = 'number'
    WRITABLE = False
    ID = 'temperature'

    async def read_value(self):
        values = self.get_peripheral().get_values()
        return [0]

```

Peripheral ports must inherit from `PeripheralPort`. They must also have a class attribute called `PERIPHERAL_CLASS` that points to their associated peripheral class.

Peripheral ports have a `get_peripheral()` that will return their associated peripheral instance. The default constructor of a peripheral port takes at least the following arguments: `address` and `peripheral_name`, the latter being optional. Knowing that the `address` uniquely identifies a peripheral, based on the supplied `address`, a new peripheral instance will be created or an already existing one will be used to associate to this port.

Any extra keyword arguments received by the constructor will be passed to the peripheral constructor, if a new peripheral instance is created.

Now let's actually use our new driver. Add the temperature port in your `qtoggleserver.conf` file (assuming `serialth.py` is somewhere in qToggleServer's Python path):

##### `qtoggleserver.conf:`
``` javascript
...
ports = [
    {
        driver = "serialth.Temperature"
        address = "/dev/ttyUSB0"
    }
]
...
```

This will give you a read-only port called `temperature`.

### Humidity Port Class

Let's now write a class for the humidity:

##### `serialth.py:`
``` python
...

class Humidity(PeripheralPort):
    PERIPHERAL_CLASS = SerialTH

    TYPE = 'number'
    WRITABLE = False
    ID = 'temperature'

    async def read_value(self):
        values = self.get_peripheral().get_values()
        return values[1]

```

Add it to your `qtoggleserver.conf`:

##### `qtoggleserver.conf:`
``` javascript
...
ports = [
    ...
    {
        driver = "serialth.Humidity"
        address = "/dev/ttyUSB0"
    }
]
...
```

This will give you a second port called `humidity`. They will share the same peripheral instance, having the same `address`.

### Base Peripheral Port Class

Even though the code so far isn't big, we don't like duplicated code and we prefer defining a common base class for our ports:

``` python
...

class SerialTHPort(PeripheralPort):
    PERIPHERAL_CLASS = SerialTH

    TYPE = 'number'
    WRITABLE = False
    
    VALUE_INDEX = None

    async def read_value(self):
        values = self.get_peripheral().get_values()
        return values[self.VALUE_INDEX]


class Temperature(SerialTHPort):
    ID = 'temperature'
    VALUE_INDEX = 0


class Humidity(SerialTHPort):
    ID = 'humidity'
    VALUE_INDEX = 1
```

### Extra Parameters

Suppose now that we want to specify the baud rate when configuring the port. We'll define it as an argument to the port class constructor which will pass it on to the peripheral:

##### `serialth.py:`
``` python

class SerialTH(Peripheral):
    TIMEOUT = 0.1  # In milliseconds

    def __init__(self, address, name, serial_baud):
        # Open serial port
        self._serial = serial.Serial(address, serial_baud, timeout=self.TIMEOUT)

        super().__init__(address, name)
    ...


class SerialTHPort(PeripheralPort):
    DEF_BAUD = 9600
    ...
    async def __init__(self, serial_path, serial_baud=DEF_BAUD, peripheral_name=None):
        super().__init__(address=serial_path, serial_baud=serial_baud, peripheral_name=peripheral_name)
```

Now make the corresponding changes in the configuration:

##### `qtoggleserver.conf:`
``` javascript
...
ports = [
    {
        driver = "serialth.Temperature"
        serial_path = "/dev/ttyUSB0"
        serial_baud = 9600
    }
    {
        driver = "serialth.Humidity"
        serial_path = "/dev/ttyUSB0"
    }
]
...
```

We prefer that serial parameters are clear to the user, so we name them `serial_path` and `serial_baud`. The former will effectively be passed for `address`, while the latter will be passed as an extra keyword argument from the port constructor to the peripheral constructor, which now expects it.

Default values were provided for both `serial_baud` and `peripheral_name`. Reasons are different, though: `peripheral_name` is simply optional by design (in fact we haven't used it at all so far), while `serial_baud` simply isn't necessary for subsequent ports of the same peripheral - it won't be used since the peripheral instance has already been created with first port. And of course, `serial_baud` may also be optional by design, having an appropriate default value.

### Custom Port IDs

The port ids so far are `temperature` and `humidity`. If we work with more than one peripheral of this kind, ids are going to clash; we need to make use of the `peripheral_name` argument:

##### `qtoggleserver.conf:`
``` javascript
...
ports = [
    {
        driver = "serialth.Temperature"
        peripheral_name = "kitchen_thermometer"
        serial_path = "/dev/ttyUSB0"
        serial_baud = 9600
    }
    {
        driver = "serialth.Humidity"
        serial_path = "/dev/ttyUSB0"
    }
]
...
```

By specifying the `peripheral_name`, our its have now become `kitchen_thermostat.temperature` and `kitchen_thermostat.humidity`. Similarly to `serial_baud`, there's no point in repeating `peripheral_name` for each port of our peripheral, as long as they share the same `serial_path` (i.e. `address`).

But what if we want to use the `serial_path` to build our ids instead of `peripheral_name`? We can override the `make_id` method:

##### `serialth.py:`
``` python
import re
...
class SerialTHPort(PeripheralPort):
    ...
    def make_id(self):
        address = self.get_peripheral().get_address()
        prefix = re.sub(r'[^a-z0-9]', '', address)
        return f'{prefix}.{self.ID}'
    ...
```

We use peripheral's `get_address` method to obtain given address, which we know is the `serial_path`. The resulted id will look something like `devttyusb0.temperature`.

### Handling Events

TODO

 * online/offline
 * enable/disable
 * cleanup
 * trigger_port_update()

### Blocking Code

### Full Example

## Peripheral Libraries

qToggleServer provides libraries for the most common peripheral connections.

### Polled Peripherals

TODO

### OneWire

TODO

### Bluetooth Low Energy

TODO

## Further Reading

TODO: source code of existing peripheral drivers

You may wish to prepare a [package](Packaging-Add-ons) of your peripheral driver, offering it as an add-on.
