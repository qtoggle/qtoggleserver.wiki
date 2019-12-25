### About

Template notifications event handlers are based on [Jinja2](https://jinja.palletsprojects.com/) template rendering engine. They allow sending notification messages having titles and/or bodies built as templates rendered with Jinja2.

### Usage

If you want to override the default template for messages, specify the `template` parameter:

##### `qtoggleserver.conf:`
``` javascript
...
event_handlers = [
    ...
    {
        ...
        template = {
            title = "An event on {{port.get_display_name()}}"
            body = "Your message body for port {{port.get_display_name()}}"
        }
        ...
    }
    ...
]
...
```

If you want to override default templates for individual event types, specify the `templates` parameter:

##### `qtoggleserver.conf:`
``` javascript
...
event_handlers = [
    ...
    {
        ...
        templates = {
            value-change = {
                title = "Value change event",
                body = "Port {{port.get_display_name()}} is now {{new_value}}{{attrs['unit']}}"
            }
            ...
        }
        ...
    }
    ...
]
...
```

### Template Context

When rendering templates, all templates receive the following common context variables:

 * `event` - the event object that was triggered
 * `type` - the event type, as string (e.g. `value-change`)
 * `timestamp` - the Unix timestamp of the event
 * `moment` - the event moment, as datetime object
 * `display_moment` - the formatted event moment, as string

Depending on the event type, other variables are available via the template context:

##### Context For `value-change` Events

 * `port` - the port object whose value has changed
 * `old_value` - the previous port value
 * `new_value` - the new port value
 * `attrs` - a dictionary with current port attributes

##### Context For `port-update` Events

 * `port` - the port object whose value has changed
 * `old_attrs` - a dictionary with the previous port attributes
 * `new_attrs` - a dictionary with the new port attributes
 * `changed_attrs` - a dictionary with changed attributes, each element being a pair of (old, new) attribute value
 * `added_attrs` - a dictionary with newly added attributes
 * `removed_attrs` - a dictionary with removed attributes
 * `value` - the current port value