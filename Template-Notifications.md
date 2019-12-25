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
