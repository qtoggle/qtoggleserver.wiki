
* [What Is A Peripheral](#what-is-a-peripheral)
* [A Complete Peripheral Driver](#a-complete-peripheral-driver)
    * [Peripheral Class](#peripheral-class)
    * [Temperature Port Class](#temperature-port-class)
    * [Humidity Port Class](#humidity-port-class)
    * [Base Peripheral Port Class](#base-peripheral-port-class)
    * [Extra Parameters](#extra-parameters)
    * [Custom Port IDs](#custom-port-ids)
    * [Enabling And Disabling](#enabling-and-disabling)
    * [Online And Offline](#online-and-offline)
    * [Cleaning Up](#cleaning-up)
    * [Logging](#logging)
    * [Exceptions](#exceptions)
    * [Blocking Code](#blocking-code)
    * [Full Example](#full-example)
* [Peripheral Libraries](#peripheral-libraries)
    * [Polled Peripherals](#polled-peripherals)
    * [OneWire](#onewire)
    * [Bluetooth Low Energy](#bluetooth-low-energy)
* [Further Reading](#further-reading)

---


## What Is A Peripheral

The [qToggle API](https://github.com/qtoggle/docs/wiki/API-Specifications) allows a device to expose *ports*. These ports are usually ways to communicate with peripherals physically or logically attached to the device.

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
        self._serial.write(b'GET\n')
        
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
    TIMEOUT = 0.1       # In seconds
    QUERY_INTERVAL = 5  # In seconds

    def __init__(self, address, name, serial_baud):
        # Open serial port
        self._serial = serial.Serial(address, serial_baud, timeout=self.TIMEOUT)

        # Remember last queried values
        self._last_query_time = 0
        self._last_values = (None, None)

        super().__init__(address, name)
    ...

class SerialTHPort(PeripheralPort):
    DEF_BAUD = 9600
    ...
    def __init__(self, serial_path, serial_baud=DEF_BAUD, peripheral_name=None):
        super().__init__(address=serial_path, serial_baud=serial_baud, peripheral_name=peripheral_name)
    ...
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

### Enabling Add Disabling

Peripherals have an internal *enabled* state, indicating if they are currently in use by ports or not. The *enabled* state of a peripheral is automatically managed by its ports: it's enabled if at least one of its ports is enabled.

To define the behvior of your peripheral when enabled or disabled, you can simply use the `is_enabled` method. In our example, we don't want to do any I/O with the serial port unless enabled:

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    def get_values(self):
        if not self.is_enabled():
            return None, None

        now = time.time()
        if now - self._last_query_time > self.QUERY_INTERVAL:
            self._last_values = self.query()
            self._last_query_time = now
        
        return self._last_values
   ...
```

This however doesn't help too much: the serial port will still be kept open while our peripheral is disabled. A better solution is to open the serial port on demand, using `handle_enable` and `handle_disable` methods:

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    def __init__(self, address, name, serial_baud):
        # Serial port will be opened on demand
        self._serial = None
        self._serial_baud = serial_baud

        # Remember last queried values
        self._last_query_time = 0
        self._last_values = (None, None)

        super().__init__(address, name)
    ...
    async def handle_enable(self):
        # Open serial port
        self._serial = serial.Serial(self.get_address(), self._serial_baud, timeout=self.TIMEOUT)
    
    async def handle_disable(self):
        # Close serial port
        self._serial.close()
        self._serial = None
```

Note that we have to set `serial_baud` as an attribute so that we can access it later, in `handle_enable` method. Alternatively, we could build the `address` in such a way that we have all details we need to connect to the serial port; for example, we could build our address as e.g. `/dev/ttyUSB0:9600` and split it to obtain our connection details.

### Online And Offline

We would like now to let the user know when the peripheral is disconnected. We have the `online` standard attribute of a port that is designed to provide this information.

As soon as we detect that our peripheral is online, we simply call its `set_online(True)`; similarly, as soon as we detect it going offline, we call `set_online(False)`. In our example, being offline means that our peripheral does not respond to requests:

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    def query(self):
        # Send the request
        self._serial.write(b'GET\n')
        
        # Wait for response up to timeout seconds
        data = self._serial.readline()

        parts = data.split(b',')
        if len(parts) != 2:
            self.set_online(False)
            return None, None
        
        self.set_online(True)
        return float(parts[0]), int(parts[1])
    ...
```

The `set_online` method can be called multiple times with the same state, without having an effect, unless the state changed.

Further customization of the peripheral class behavior when online state changes can be done by overridding the `handle_online` and `handle_offline` methods. By default, they simply call `trigger_port_update`, which will trigger `port-update` events on all (enabled) associated ports, effectively updating their `online` attribute.

### Cleaning Up

Our peripheral may start a task that requires a proper shut down when the server is stopped. Or it may open a resource that needs to be freed on a clean server shut down.

For the sake of our example, let's suppose we want to cleanly close the serial port when shutting down, even though that automatically happens. Cleaning up at the end of the peripheral lifecycle can be done by overridding the `handle_cleanup` method:

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    async def handle_cleanup(self):
        await super().handle_cleanup()
        if self._serial:
            self._serial.close()
            self._serial = None
```

Normally the `_serial` attribute should be `None` at this point, as the `handle_disable` method will automatically be called when server is stopped.

### Logging

What if we want some debugging information about how things go with our peripheral? The `Peripheral` class inherits from `LoggableMixin`, which means that we can call methods like `error` and `debug` on our peripheral objects:

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    def query(self):
        self.debug('requesting values')
    
        # Send the request
        self._serial.write(b'GET\n')
        
        # Wait for response up to timeout seconds
        data = self._serial.readline()

        parts = data.split(b',')
        if len(parts) != 2:
            self.set_online(False)
            self.error('got unexpected response: %s', data.decode())
            return None, None
        
        self.set_online(True)
        self.debug('got values: %s', data.decode())
        return float(parts[0]), int(parts[1])
    ...
```

By default, our peripheral's logger will have the base `peripheral` Python module logger as parent. To use the `serialth` module logger as parent, set the `logger` class attribute:

##### `serialth.py:`
``` python
logger = logging.getLogger(__name__)
...

class SerialTH(Peripheral):
    logger = logger
    ...
```

### Exceptions

Let's make use of dedicated exceptions to signal errors that appear when communicating with our peripheral:

##### `serialth.py:`
``` python
class SerialTHException(Exception):
    pass


class Timeout(SerialTHException):
    pass


class UnexpectedResponse(SerialTHException):
    pass


class SerialTH(Peripheral):
    ...
    def query(self):
        self.debug('requesting values')

        # Send the request
        self._serial.write(b'GET\n')

        # Wait for response up to timeout seconds
        data = self._serial.readline()
        if not data:
            self.set_online(False)
            raise Timeout(f'Peripheral did not respond after {self.TIMEOUT} seconds')

        parts = data.split(b',')
        if len(parts) != 2:
            self.set_online(False)
            raise UnexpectedResponse(f'Unexpected data received: {data.decode()}')

        self.set_online(True)
        self.debug('got values: %s', data.decode())
        return float(parts[0]), int(parts[1])
    ...
```

### Blocking Code

So far we've got a peripheral that is queried each 5 seconds, at most, and is expected to respond in the following 100 ms. *Not great, not terrible*. Why? well, the code is actually usable as is, but what if we have to deal with 10 sensors at the same time? Out of 5 seconds, our server would be blocked for 1 second; having our server blocked for 20% of its running time is far from great.

But we can do better. We have (at least) the following options:

 1. Always read available serial data, without blocking, and use a buffer to gather bytes, until we have our response.
 2. Use `pyserial-asyncio` instead of `pyserial`.
 3. Use threading to do blocking I/O.

While the correct approach in this particular case would be either (1) or (2), we're going to use number (3). Why? Because it is more general (we might encounter cases where code simply cannot be non-blocking).

The `Peripheral` class comes with a handy mechanism of running blocking code in a separate, dedicated thread. Everything is taken care of, including starting, feeding, collecting results and stopping the thread. All you have to do is call `run_threaded` with your blocking function and its arguments.

##### `serialth.py:`
``` python
class SerialTH(Peripheral):
    ...
    async def get_values(self):
        now = time.time()
        if now - self._last_query_time > self.QUERY_INTERVAL:
            self._last_values = await self.run_threaded(self.query)
            self._last_query_time = now
        
        return self._last_values
    ...

class SerialTHPort(PeripheralPort):
    ...
    async def read_value(self):
        values = await self.get_peripheral().get_values()
        return values[self.VALUE_INDEX]
    ...
```

Note that our `get_values` method is now async.

### Full Example

All ideas expressed above are put together into a full example, below:

##### `serialth.py:`
``` python
import logging
import re
import serial
import time

from qtoggleserver.lib.peripheral import Peripheral, PeripheralPort


logger = logging.getLogger(__name__)


class SerialTHException(Exception):
    pass


class Timeout(SerialTHException):
    pass


class UnexpectedResponse(SerialTHException):
    pass


class SerialTH(Peripheral):
    TIMEOUT = 0.1       # In seconds
    QUERY_INTERVAL = 5  # In seconds

    logger = logger

    def __init__(self, address, name, serial_baud):
        # Serial port will be opened on demand
        self._serial = None
        self._serial_baud = serial_baud

        # Remember last queried values
        self._last_query_time = 0
        self._last_values = (None, None)

        super().__init__(address, name)

    def query(self):
        self.debug('requesting values')

        # Send the request
        self._serial.write(b'GET\n')

        # Wait for response up to timeout seconds
        data = self._serial.readline()
        if not data:
            self.set_online(False)
            raise Timeout(f'Peripheral did not respond after {self.TIMEOUT} seconds')

        parts = data.split(b',')
        if len(parts) != 2:
            self.set_online(False)
            raise UnexpectedResponse(f'Unexpected data received: {data.decode()}')

        self.set_online(True)
        self.debug('got values: %s', data.decode())
        return float(parts[0]), int(parts[1])

    async def get_values(self):
        now = time.time()
        if now - self._last_query_time > self.QUERY_INTERVAL:
            self._last_values = await self.run_threaded(self.query)
            self._last_query_time = now

        return self._last_values

    async def handle_enable(self):
        # Open serial port
        self._serial = serial.Serial(self.get_address(), self._serial_baud, timeout=self.TIMEOUT)

    async def handle_disable(self):
        # Close serial port
        self._serial.close()
        self._serial = None

    async def handle_cleanup(self):
        await super().handle_cleanup()
        if self._serial:
            self._serial.close()
            self._serial = None


class SerialTHPort(PeripheralPort):
    DEF_BAUD = 9600
    PERIPHERAL_CLASS = SerialTH

    TYPE = 'number'
    WRITABLE = False

    VALUE_INDEX = None

    def __init__(self, serial_path, serial_baud=DEF_BAUD, peripheral_name=None):
        super().__init__(address=serial_path, serial_baud=serial_baud, peripheral_name=peripheral_name)

    async def read_value(self):
        values = await self.get_peripheral().get_values()
        return values[self.VALUE_INDEX]

    def make_id(self):
        address = self.get_peripheral().get_address()
        prefix = re.sub(r'[^a-z0-9]', '', address)
        return f'{prefix}.{self.ID}'


class Temperature(SerialTHPort):
    ID = 'temperature'
    VALUE_INDEX = 0


class Humidity(SerialTHPort):
    ID = 'humidity'
    VALUE_INDEX = 1
```


## Peripheral Libraries

qToggleServer provides libraries for the most common peripheral connections. Moreover, there are patterns that often apply to many peripherals, patterns for which qToggleServer provides a common, reusable implementation.

### Polled Peripherals

TODO

### OneWire

TODO

### Bluetooth Low Energy

TODO


## Further Reading

TODO: source code of existing peripheral drivers

You may wish to prepare a [package](Packaging-Add-ons) of your peripheral driver, offering it as an add-on.
