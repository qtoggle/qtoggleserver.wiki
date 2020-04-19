
* [About](#about)
* [Installing The App](#installing-the-app)
* [Usage](#usage)
     * [Login](#login)
     * [Dashboard](#dashboard)
     * [Ports](#ports)
     * [Devices](#devices)
     * [Settings](#settings)
* [Updating](#updating)

---


## About

qToggleServer comes with a friendly user interface (also called *frontend*) which comes in the form of a [*progressive web application*](https://en.wikipedia.org/wiki/Progressive_web_application). It is designed to be used on smartphones, tablets and just as well on laptops/desktop machines.

This page is not intended as a manual for the app, but rather a very quick walk through fitted with screenshots.


## Installing The App

Simply use your browser to access the IP address of your qToggleServer setup. By default it listens on port `8888`, unless you have changed the [[server configuration|qtoggleserver.conf#server]] or you're using a reverse proxy.

Being a *progressive web app*, don't expect to find it in Google Play Store or Apple's App Store. If you've set up a proper domain name with HTTPS access ([qToggleOS](https://github.com/qtoggle/qtoggleos) makes it easier to do it), your smartphone should prompt you to add the app to *home screen*, meaning that it will also show up along your installed apps. Otherwise, manually add it to *home screen* using the browser menu.


## Usage

The app should be fairly easy to use, once you're familiar with qToggle. You can go through the [Basic Notions](https://github.com/qtoggle/docs/wiki/Basic-Notions) page for a crash course.

### Login

[[/images/frame-app-login.png]]

Upon first visit, you should be prompted to install the app. Being a PWA, you'll simply have to *add the app to homescreen*. After having it installed, you can find it through your apps as well as uninstall it at any time.

When prompted for login for the first time, use `admin` with empty password.

:warning: It is **highly recommended** that you set proper passwords int the [Settings](#settings) page of the app.

### Dashboard

The dashboard section is probably where you'll spend most of your time when using qToggleServer. Here you can create *panels* and *groups* of panels:

[[/images/frame-app-panel.png]]

In panel *edit mode*, you can add, move around, resize, remove and configure *widgets*:

[[/images/frame-app-panel-edit.png]]

Widgets usually require selecting one or more ports, whose values will be displayed and/or changed by the widget upon interaction:

[[/images/frame-app-panel-widget-configure.png]]

### Ports

The ports section is only accessible to administrators and allows adding, removing and configuring ports.

If you have slave devices management enabled in your [qtoggleserver.conf](https://github.com/qtoggle/qtoggleserver/wiki/qtoggleserver.conf#slaves) (by default they are enabled), you'll have to first select the device whose ports you'll be editing. The first device in the list represents the hub (master device) itself.

[[/images/frame-app-ports.png]]

### Devices

The ports section is only accessible to administrators and allows adding, removing and configuring slave devices.

[[/images/frame-app-devices.png]]

### Settings

The ports section is only accessible to administrators and allows configuring the hub (master device) itself. You'll notice many similarities between the settings page and slave device page:

[[/images/frame-app-settings-form.png]]


## Updating

The web app is bundled with the qToggleServer package. This means that you'll get an app update whenever you update your qToggleServer installation.

Being a web app, the update process is taken care of automatically by your browser as soon as you reopen or refresh the app. You can either close it and reopen it or you can use the *pull-to-refresh* function to make sure your app is up-to-date.
