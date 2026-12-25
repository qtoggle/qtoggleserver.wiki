* [About](#about)
* [Official Add-ons](#official-add-ons)
* [Installation](#installation)
    * [Installing From PyPI](#installing-from-pypi)
    * [Installing From URL](#installing-from-url)
    * [Installing From Git](#installing-from-git)
    * [Installing From Local Archive](#installing-from-local-archive)
* [Creating New Add-ons](#creating-new-add-ons)

---


## About

Add-ons are Python packages that can be installed along with qToggleServer to extend its functionality. Add-ons usually provide drivers for peripherals, or event handlers that connect qToggleServer to other services.


## Official Add-ons

You can browse the add-ons that are maintained by the qToggle team [here](https://github.com/orgs/qtoggle/repositories?q=qtoggleserver-*&type=all&language=&sort=name).

## Installation

How you install an add-on depends on how you run qToggleServer:

 * **On [qToggleOS](https://github.com/qtoggle/qtoggleos)**, run `addons install <package>`. See [Installing Add-ons](https://github.com/qtoggle/qtoggleos/wiki/Installing-Add-ons).
 * **In a Docker container**, use `pip` inside the container. See [Install In Docker](Install-In-Docker#installing-add-ons).
 * **As a Python package**, use `pip`, as shown below.

Restart qToggleServer after you install an add-on. Then follow the instructions of the add-on. Drivers for peripherals and event handlers are used from the web app, as described in [Peripheral Drivers](Peripheral-Drivers#installing-and-using-peripheral-drivers) and [Event Handlers](Event-Handlers#adding-an-event-handler).

A few remarks about `pip`:
 * If you installed qToggleServer system-wide, as `root`, you'll have to run the following commands using `sudo`.
 * If you installed qToggleServer in a virtual environment, you'll have to activate it first.

### Installing From PyPI

If the add-on package is public, it most likely is present on the PyPI public package index. If that is the case, run:

    $ pip install <package>
    
For example, the following command installs `qtoggleserver-rpigpio` from PyPI:

    $ pip install qtoggleserver-rpigpio

### Installing From URL

If the package is located on a remote server, at a certain URL, run:

    $ pip install <url>

For example, the following command installs `qtoggleserver-rpigpio` from a given URL:

    $ pip install https://github.com/qtoggle/qtoggleserver-rpigpio/archive/version-1.0.2.tar.gz

### Installing From Git

If you want to install a package corresponding to a specific branch or tag in a Git repository, use:

    $ pip install git+ssh://git@your-git-server.com/path/to/repo.git@version

Or, if you want to use HTTP instead of SSH, run:

    $ pip install git+https://your-git-server.com/path/to/repo.git@version_or_tag

For example, the following command installs `qtoggleserver-rpigpio` from GitHub, at version 1.0.2:

    $ pip install git+https://github.com/qtoggle/qtoggleserver-rpigpio.git@version-1.0.2

### Installing From Local Archive

If you have the package archive file locally, on your filesystem, run:

    $ pip install /path/to/package.tar.gz
    
For example, the following command installs `qtoggleserver-rpigpio` from a local archive:

    $ pip install /home/user/Downloads/qtoggleserver-rpigpio-1.0.2.tar.gz


## Creating New Add-ons

If you want to create your own add-on, whether you want to publish it or keep it for yourself, you should start by setting up a [[development environment|Environment-Setup]].

The next step would be [[writing a port driver|Writing-Port-Drivers]] or [[writing a peripheral driver|Writing-Peripheral-Drivers]].

When you're done with the local development, you should [[package your add-on|Packaging-Add-ons]] so that you can distribute and install it.
