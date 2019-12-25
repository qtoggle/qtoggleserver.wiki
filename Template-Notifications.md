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
                message = "Port {{port.get_display_name()}} is now {{new_value}}{{attrs['unit']}}"
            }
            ...
        }
        ...
    }
    ...
]
...
```

