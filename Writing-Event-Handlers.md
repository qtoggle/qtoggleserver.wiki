* [What Is An Event Handler](#what-is-an-event-handler)
* [A Complete Event Handler](#a-complete-event-handler)
    * [The Class](#the-class)
    * [Parameters In The User Interface](#parameters-in-the-user-interface)
    * [Reacting To Events](#reacting-to-events)
    * [Cleaning Up](#cleaning-up)
    * [Logging](#logging)
    * [Full Example](#full-example)
* [Sending Messages](#sending-messages)
* [Good To Know](#good-to-know)
* [Distributing Your Driver](#distributing-your-driver)

---


## What Is An Event Handler

An event handler reacts to what happens on the device: a port changes its value, a slave device goes offline, and so on. [[Event Handlers]] shows how they are used.

A driver of an event handler is a Python class. There are three base classes to choose from:

| Base class | Use it for |
|---|---|
| `qtoggleserver.lib.filter_event_handler.FilterEventHandler` | Most handlers. The user can filter the events, and there's a method for each type of event. |
| `qtoggleserver.lib.template_notifications.TemplateNotificationsHandler` | Handlers that send messages. It adds templates and default messages to the above. |
| `qtoggleserver.core.events.Handler` | Handlers that need all events as they are, without a filter. |


## A Complete Event Handler

Let's write a handler that sends the new value of a port to a web service, each time it changes.

### The Class

##### `valuesender.py:`
``` python
import aiohttp

from qtoggleserver.lib.filter_event_handler import FilterEventHandler


class ValueSender(FilterEventHandler):
    def __init__(self, *, url: str, token: str | None = None, timeout: int = 10, **kwargs) -> None:
        self._url: str = url
        self._timeout: aiohttp.ClientTimeout = aiohttp.ClientTimeout(total=timeout)
        self._headers: dict[str, str] = {'Authorization': f'Bearer {token}'} if token else {}
        self._session: aiohttp.ClientSession | None = None

        super().__init__(**kwargs)
```

The arguments of the constructor are the parameters that the user fills in. Always name them in the constructor, and pass the remaining `kwargs` to the parent class, which takes the filter, for example.

### Parameters In The User Interface

The names, the types and the defaults in the form come from the type hints of the constructor. Everything else goes into `PARAMS`, by parameter name:

##### `valuesender.py:`
``` python
...
class ValueSender(FilterEventHandler):
    DISPLAY_NAME = 'Value Sender'
    DESCRIPTION = 'Sends the values of ports to a web service.'

    PARAMS = {
        'url': {'display_name': 'URL', 'description': 'The address of the web service.', 'min': 1},
        'token': {'display_name': 'Token', 'sensitive': True},
        'timeout': {'display_name': 'Timeout', 'unit': 's', 'min': 1, 'max': 30}
    }
    ...
```

This works the same as for peripherals. See [Parameters In The User Interface](Writing-Peripheral-Drivers#parameters-in-the-user-interface) for all that `PARAMS` can do.

### Reacting To Events

Implement the methods for the types of events that you need. They are called only for events that the user's filter accepts:

##### `valuesender.py:`
``` python
...
class ValueSender(FilterEventHandler):
    ...
    async def on_value_change(self, event, port, old_value, new_value, attrs) -> None:
        if self._session is None:
            self._session = aiohttp.ClientSession(
                headers=self._headers, timeout=self._timeout, raise_for_status=True
            )

        data = {'id': port.get_id(), 'value': new_value, 'time': event.get_timestamp()}
        async with self._session.post(self._url, json=data):
            self.debug('sent the value of %s', port.get_id())
```

These are all the methods:

| Method | Arguments, after `event` |
|---|---|
| `on_event` | none; it's called for each accepted event, before the more specific method |
| `on_value_change` | `port`, `old_value`, `new_value`, `attrs` |
| `on_port_update` | `port`, `value`, `old_attrs`, `new_attrs`, `changed_attrs`, `added_attrs`, `removed_attrs` |
| `on_port_add`, `on_port_remove` | `port`, `value`, `attrs` |
| `on_device_update` | `old_attrs`, `new_attrs`, `changed_attrs`, `added_attrs`, `removed_attrs` |
| `on_full_update` | none |
| `on_slave_device_update` | `slave`, `old_attrs`, `new_attrs`, `changed_attrs`, `added_attrs`, `removed_attrs` |
| `on_slave_device_add`, `on_slave_device_remove` | `slave`, `attrs` |

`changed_attrs` holds a pair of the old and the new value for each attribute that has changed.

Use the values from the arguments, not those of the `port` object. An event is handled a little after it happened, and the port may have changed again since then.

### Cleaning Up

A handler can be changed, removed or turned off while the server runs. Release everything that yours has started in `cleanup`, such as connections and tasks:

##### `valuesender.py:`
``` python
...
class ValueSender(FilterEventHandler):
    ...
    async def cleanup(self) -> None:
        if self._session:
            await self._session.close()
            self._session = None
```

The server first lets the handler finish with the events that it already has, for at most 10 seconds.

A handler that is turned off is still created, and cleaned up right away. So if your constructor starts something, `cleanup` must stop it. Start things after the call to the constructor of the parent class, which refuses a wrong filter.

### Logging

Use the logging methods of the handler itself: `self.debug()`, `self.info()`, `self.warning()` and `self.error()`. Their lines tell the ID of the handler. Set the `logger` attribute to group them under the name of your module:

##### `valuesender.py:`
``` python
import logging
...
class ValueSender(FilterEventHandler):
    logger = logging.getLogger(__name__)
    ...
```

You don't have to catch exceptions. If one of your methods raises one, it's logged, and the handler goes on with the next event.

### Full Example

##### `valuesender.py:`
``` python
import logging

import aiohttp

from qtoggleserver.lib.filter_event_handler import FilterEventHandler


class ValueSender(FilterEventHandler):
    DISPLAY_NAME = 'Value Sender'
    DESCRIPTION = 'Sends the values of ports to a web service.'

    PARAMS = {
        'url': {'display_name': 'URL', 'description': 'The address of the web service.', 'min': 1},
        'token': {'display_name': 'Token', 'sensitive': True},
        'timeout': {'display_name': 'Timeout', 'unit': 's', 'min': 1, 'max': 30}
    }

    logger = logging.getLogger(__name__)

    def __init__(self, *, url: str, token: str | None = None, timeout: int = 10, **kwargs) -> None:
        self._url: str = url
        self._timeout: aiohttp.ClientTimeout = aiohttp.ClientTimeout(total=timeout)
        self._headers: dict[str, str] = {'Authorization': f'Bearer {token}'} if token else {}
        self._session: aiohttp.ClientSession | None = None

        super().__init__(**kwargs)

    async def on_value_change(self, event, port, old_value, new_value, attrs) -> None:
        if self._session is None:
            self._session = aiohttp.ClientSession(
                headers=self._headers, timeout=self._timeout, raise_for_status=True
            )

        data = {'id': port.get_id(), 'value': new_value, 'time': event.get_timestamp()}
        async with self._session.post(self._url, json=data):
            self.debug('sent the value of %s', port.get_id())

    async def cleanup(self) -> None:
        if self._session:
            await self._session.close()
            self._session = None
```

To try it, put the file somewhere on the Python path of the server. Then add an event handler in the web app, pick _Custom_ as the driver and type `valuesender.ValueSender`.


## Sending Messages

If your handler sends messages to people, use `TemplateNotificationsHandler`. It has default messages for all types of events, lets the user write other ones, and can stay quiet while the server starts. See [[Template Notifications]]. You only need to send a message:

##### `mynotifier.py:`
``` python
from qtoggleserver.lib.template_notifications import TemplateNotificationsHandler


class MyNotifier(TemplateNotificationsHandler):
    async def push_message(self, event, title: str, body: str | None = None, **kwargs) -> None:
        ...  # send the title and the body
```

See [qtoggleserver-pushover](https://github.com/qtoggle/qtoggleserver-pushover) for a complete example.

Implement `push_template_message(event, context)` instead if your messages have no title. It must render the template itself, with `await self.render(event.get_type(), context)`. See [qtoggleserver-mqtt](https://github.com/qtoggle/qtoggleserver-mqtt).


## Good To Know

 * **Each handler has a queue of its own.** It handles one event at a time, in the order in which they happened. A slow handler doesn't delay the server or other handlers.
 * **Each event may take up to 30 seconds.** After that, the server gives up on it and goes on with the next one. Set `HANDLE_TIMEOUT` on your class for another limit.
 * **Don't block.** All handlers share one thread with the rest of the server, so use `async` libraries. Run blocking code in another thread, for example with `asyncio.to_thread()`.
 * **A filter can only name the types of events that the server itself has.** To handle those that an add-on defines, use `Handler` as the base class.


## Distributing Your Driver

If you distribute your driver as a package, list it in its `pyproject.toml`. Otherwise, the list of drivers only shows it while an event handler uses it:

##### `pyproject.toml:`
``` toml
[project.entry-points."qtoggleserver.event_handlers"]
value-sender = "valuesender:ValueSender"
```

The name on the left is not used, but it has to be there.
