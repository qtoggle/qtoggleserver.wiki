 * [A Very Simple Port](#a-very-simple-port)
 * [Port Initialization Parameters](#port-initialization-parameters)
 * [Making Port Read-only](#making-port-read-only)
 * [An Additional Attribute](#an-additional-attribute)
 * [Another Additional Attribute](#another-additional-attribute)
 * [Attribute Definition Fields](#attribute-definition-fields)
 * [Attribute Getters & Setters](#attribute-getters--setters)
 * [Port Tweaks](#port-tweaks)
 * [Further Reading](#further-reading) 

---


## A Very Simple Port

Port drivers are Python classes that inherit `qtoggleserver.core.ports.Port`. A very simple driver can be written as follows:

##### `simpleport.py:`
``` python
from qtoggleserver.core import ports


class SimplePort(ports.Port):
    TYPE = ports.TYPE_BOOLEAN

    def __init__(self):
        super().__init__(port_id='simple_port1')
        self._value = None
    
    def read_value(self):
        return self._value

    def write_value(self, value):
        self.debug('writting value %s' % value)
        self._value = value
```

Assuming that you placed your `simpleport.py` somewhere in the Python path, add the port in your `qtoggleserver.conf` file:

##### `qtoggleserver.conf:`
``` ini
...
ports = [
    {
        driver = "simpleport.SimplePort"
    }
]
...
```

To get you started with port driver development, you can run qToggleServer with a custom Python path set to your working directory:

    $ PYTHONPATH=/path/to/your/simpleport/dir qtoggleserver -c /path/to/qtoggleserver.conf 


## Port Initialization Parameters

Now let's add some parameters that will be passed to the port upon initialization. `number` allows choosing the port id, while `def_value` allows supplying a default initial value.

##### `simpleport.py:`
``` python
...
    def __init__(self, number, def_value=None):
        super().__init__(port_id=f'simple_port{number}')
        self._value = def_value
...
```

##### `qtoggleserver.conf:`
``` ini
...
ports = [
    {
        driver = "simpleport.SimplePort"
        number = 1
        def_value = true
    }
]
...
```


## Making Port Read-only

Suppose now that we want to make our port *read-only*. This basically boils down to setting the common port attribute `writable` to `false`. This can be done by simply hardcoding the value to a class attribute having the corresponding uppercase name:

##### `simpleport.py:`
``` python
...
class SimplePort(ports.Port):
    TYPE = ports.TYPE_BOOLEAN
    WRITABLE = False
...
```


## An Additional Attribute

What if we want to allow the user to control the writable flag of our port? We can define an additional port attribute called `allow_writing` that controls it:

##### `simpleport.py:`
``` python
...
class SimplePort(ports.Port):
    TYPE = ports.TYPE_BOOLEAN

    ADDITIONAL_ATTRDEFS = {
        'allow_writing': {
            'display_name': 'Allow Writing',
            'description': 'Controls the port writable flag.',
            'type': 'boolean',
            'modifiable': True,
            'group': 'Details',
            'order': 290
        }
    }
    ...
    async def attr_is_writable(self):
        return await self.get_attr('allow_writing')
    ...
...
```

While the `ADDITIONAL_ATTRDEFS` part might be quite straight-forward, the new `attr_is_writable` method surely needs some explanations. First off, all attribute getters and setters are expected to be `async`; they also need to start with `attr_`. Boolean getters are prefixed with `is_`, while numeric and string getters would have a `get_` prefix. The name of the attribute, in lowercase, comes in last (in this case, `writable`). The `attr_is_writable` method simply says that the standard `writable` attribute will have the same value as the user-defined `allow_writing` attribute.

The optional `group` and `order` fields tell clients where to show the attribute. Here, `allow_writing` joins the standard Details group, after its standard attributes. See [Groups and Order](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.4#groups-and-order) for the standard groups and their order numbers. Clients decide where to show an attribute without a `group`.


## Another Additional Attribute

Let's now define a second additional attribute, of type `string` and with some choices. Supposing that our port comes in three models called `Model A`, `Model B` and `Model C`, we'll call our attribute simply `model`.

##### `simpleport.py:`
``` python
...
class SimplePort(ports.Port):
    ADDITIONAL_ATTRDEFS = {
        ...
        'model': {
            'display_name': 'Model',
            'description': 'Choose the model of your port.',
            'type': 'string',
            'modifiable': True,
            'choices': [
                {'value': 'a', 'display_name': 'Model A'},
                {'value': 'b', 'display_name': 'Model B'},
                {'value': 'c', 'display_name': 'Model C'}
            ]
        }
    }
    ...
    async def attr_get_model(self):
        # Determine your attribute value here
        self.debug('returning hardcoded model "b"')
        return 'b'

    async def attr_set_model(self, value):
        # Do what you need with your new attribute value
        self.debug('setting model to %s', value)
    ...
...
```

Defining the getter/setter pair allows us to implement custom logic when reading and writing the attribute value.


## Attribute Definition Fields

The API specification describes all the fields of an [attribute definition](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.4#attributes), such as `min`, `max`, `pattern`, `choices` or `unit`. The server checks new values against them, so your setter only gets values that match. Every definition needs a `type`, a `description` and a `modifiable` field.

### Lists, Objects and Unions

An attribute may hold more than a simple value. See [Lists, Objects and Unions](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.4#lists-objects-and-unions) for all the details.

##### `simpleport.py:`
``` python
...
class SimplePort(ports.Port):
    ADDITIONAL_ATTRDEFS = {
        ...
        'tones': {
            'display_name': 'Tones',
            'description': 'The tones to play, in hertz.',
            'type': 'list',
            'items': {'type': 'number', 'integer': True, 'min': 20, 'max': 20000},
            'max': 8,
            'modifiable': True
        },
        'request': {
            'display_name': 'Request',
            'description': 'How to reach your port.',
            'type': 'object',
            'properties': {
                'url': {'type': 'string', 'display_name': 'URL', 'required': True, 'min': 1},
                'timeout': {'type': 'number', 'default': 10},
                'headers': {'type': 'object', 'values': {'type': 'string'}}
            },
            'modifiable': True
        },
        'address': {
            'display_name': 'Address',
            'description': 'A register number, or a hexadecimal text such as 0x1F.',
            'type': 'union',
            'variants': [
                {'type': 'number', 'integer': True, 'min': 0},
                {'type': 'string', 'pattern': '^0x[0-9a-fA-F]+$'}
            ],
            'modifiable': True
        }
    }

    def __init__(self, port_id):
        super().__init__(port_id)

        self._tones = []
        self._request = {'url': 'http://example.com'}
        self._address = 16
...
```

 * `tones` is a list. `min` and `max` limit the number of items, and `unique` refuses items that repeat.
 * `request` is an object with fixed keys. Its `headers` are an object whose keys are free, so any text is a valid key.
 * `address` is a union: its value may match any of the `variants`.

The `default` field only tells clients what a missing key means. The server doesn't fill it in, so use the same value in your code, e.g. `self._request.get('timeout', 10)`.

### Passwords and Other Secrets

Set `sensitive` to `True` for attributes that hold a secret, such as a password or a token. Clients, expressions, event handlers and logs then see only `"set"`, or an empty text when there is no value. Your port still has the actual value, in `self._<name>` or through `get_attr()`.

### Fields for the Server Only

Fields that start with an underscore are never sent to clients:

 * `_enabled` tells whether the port has the attribute. Use a function to decide while the port is running.
 * `_persisted` set to `False` keeps the server from restoring the saved value when it starts. Use it when the actual value is kept somewhere else, such as on your hardware.

The names of your own private fields may start with an underscore, too.

The `_enabled`, `modifiable`, `min` and `max` fields may be functions, which may be `async`. They are called with the port:

``` python
'level': {
    'description': 'The volume level.',
    'type': 'number',
    'modifiable': lambda port: port.is_enabled(),
    ...
}
```

The results are kept until an attribute of the port is set. Call `self.invalidate_attrdefs()` when they change for another reason.

### Attribute Names

The API specification has a list of [reserved identifiers](https://github.com/qtoggle/docs/wiki/The-qToggle-API-1.4#reserved-identifiers), which can't be used as attribute names. Since the server looks for attribute values in `self._<name>`, also stay away from names that the port class itself uses, such as `loaded`, `schema`, `sequence` or `removed`.


## Attribute Getters & Setters

Whether we're talking about standard or additional port attributes, the procedure used to obtain their values is the same:

1. First, if a port method having the name `attr_get_<name>` (`attr_is_<name>` for booleans) exists, it is called and, if it returns a value other than `None`, the returned value is considered the attribute value.
2. Then, a port property called `_<name>` is looked up and, if it exists and is not `None`, it's considered the attribute value.
3. Then, if a port method having the name `attr_get_default_<name>` (`attr_is_default_<name>` for booleans) exists, it is called and, if it returns a value other than `None`, the returned value is considered the attribute value.
4. Lastly, a port property called <NAME> is looked up and, if it exists and is not `None`, it's considered the attribute value.
5. If none of the above provided a value, the port is considered as not having that attribute.

Here's the procedure used to set attribute values:

1. First, if a port method having the name `attr_set_<name>` exists, it is called with the new value as parameter.
2. Otherwise, a port property called `_<name>` is looked up and, if it exists, it is assigned the new value.

Properties in uppercase, following `<NAME>` pattern are never changed, being considered constants and often used to provide default attribute values.


## Port Tweaks

The following port class-level constants affect the functioning of ports:

 * `WRITE_VALUE_QUEUE_SIZE` defaults to `16` and controls the maximum number of queued values to be written to the port. Set it to `1` if you don't want value write queuing.


## Further Reading

Once you know how to write a basic port driver, you might be interested in writing complex ports for [peripherals](Writing-Peripheral-Drivers).

[Packaging](Packaging-Add-ons) your port driver into an add-on might also be something of interest.
