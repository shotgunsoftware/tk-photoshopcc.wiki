The Shotgun engine for Photoshop CC provides a platform for integrating Shotgun
into your Photoshop CC workflow. It consists of a standard Shotgun Pipeline
Toolkit engine and an Adobe CC extension built upon Adobe's [Common
Extensibility Platform](http://www.adobe.com/devnet/creativesuite/articles/adobe-cep-apis.html) (CEP).

Once enabled, a **Shotgun** panel becomes available in Photoshop CC which
displays information about the current Shotgun context as well as the commands
that are registered for the apps installed in that context.

<center>
![Shotgun engine for Photoshop CC](images/photoshopcc_extension.png)
</center>

# Overview

The Shotgun extension panel uses the same color palette and basic layout as
native Photoshop CC panels. It is comprised of 5 components:

<center>
![Components](images/extension_components.png)
</center>


1. **Context Header** - Thumbnail and fields for the current context
2. **Favorites Shelf** - Designed to show the most commonly used apps for the current context
3. **Command List** - All non-favorited commands for the current context
4. **Panel Flyout Menu** - Additional context related commands and debugging tools
5. **Logging Console** - A console overlay that displays logging output for debugging

These components are outlined in the following sections:

## Context Header

The context header is a customizable area which can display information about
the current Shotgun context.

<center>
![Context Header](images/extension_header.png)
</center>

The context is determined by the currently open
document. The [Shotgun Workfiles](https://support.shotgunsoftware.com/hc/en-us/articles/219033088-Your-Work-Files)
app is typically used to browse to a Shotgun context and either open an existing
file or create a new once. Once the context is determined by the engine, the
header will update to display the context's thumbnail field detail. The field
information is controlled by a hook. For information on how to customize the
field display, see the [Installation & Configuration > Context Fields Display
Hook](#Context_Fields_Display_hook) section below.

It should also be noted that since Photoshop CC is a multiple document interface,
the context, and therefore the Shotgun extension, will update as you change the
active document. It is important that artists understand this behavior,
especially when working in multiple Shotgun contexts simultaneously.

## Favorites Shelf

The favorites shelf is similar to the menu favorites available in other Shotgun
DCC integrations such as Maya and Houdini. This section of the interface makes
the most commonly used Toolkit apps readily available and easy to find just
under the context header.

<center>
![Shelf](images/extension_shelf.png)
</center>

The shelf displays the favorited commands as buttons that, when moused over,
transition from grayscale to color and display their name in the label at the
top. Tooltips for the buttons will show by hovering the mouse above them.

Clicking one of the buttons will trigger the callback for the registered command
to execute.

For details on how to specify command favorites, see the [Installation &
Configuration > Shelf Favorites](#Shelf Favorites) section below.

## Command List

The command list shows the other "regular" commands that are registered for the
current context.

<center>
![Commands](images/extension_commands.png)
</center>

Typically, apps installed within a pipeline configuration will register one or
more commands that are displayed here. If the commands are not identified as
favorites, and are not identified as context menu commands, they will display
here.

The command list buttons behave in a manner similar to those in the favorites
shelf. The only real difference is that they display as a list with the full
name to the right of their icon.

## Panel Flyout Menu

Any commands registered as context menu commands will show in the Shotgun
extension panel's flyout menu.

<center>
![Flyout Menu](images/extension_flyout.png)
</center>

Like the other command areas, these commands will change along with the context.
Commands such as **Jump to Shotgun** and **Jump to Filesystem** will always be
available here.

## Logging Console

The logging console shows all the logging output from both the CEP javascript
interpreter and Toolkit's python process.

<center>
![Console](images/extension_console.png)
</center>

If there are any issues with the extension that require support, the logging
console output is extremely useful for helping the Shotgun Support team debug
the problem.

# Installation & Configuration

Installation of the Shotgun Engine for Photoshop CC follows the same protocol
as the other Shotugn integrations. For information on installing engines and
apps, see the [Administering Toolkit](https://support.shotgunsoftware.com/hc/en-us/articles/219033178-Administering-Toolkit)
article. In addition, you can reference the [default toolkit config](https://github.com/shotgunsoftware/tk-config-default)
as an example of how to configure the integration.

The extension itself is bundled with the engine and the engine handles
installation automatically on the first launch of Photoshop CC after
configuration. The extension is installed on the artist's local machine in the
standard, OS-specific CEP extension directories:

```shell
# Windows
> C:\Users\[user name]\AppData\Roaming\Adobe\CEP\extensions\

# OS X
> ~/Library/Application Support/Adobe/CEP/extensions/
```

Each time Photoshop CC is launched, the engine bootstrap code will check the
version of the extension that is bundled with the engine against the version
that is installed on the machine. This means that after an engine update,
assuming a new version of the extension came with it, the installed extesion
will be automatically updated to the newly bundled version.

## Enabling the Extension

Once the extension is installed, it will need to be launched via the extensions
menu in Photoshop CC.

<center>
![Extensions Menu](images/extensions_menu.png)
</center>

This will only need to be done once and the Shotgun extension panel can remain
in the Photoshop CC layout without having to be enabled on subsequent launches.

Once enabled, and on future launches, the extension panel will display a loading
screen while the Shotgun integration is bootstrapping.

<center>
![Loading screen](images/loading_screen.png)
</center>

This screen typically displays for a few seconds before the current context is
determined and the commands are displayed.

## Shelf Favorites

## Context Fields Display Hook

## Unknown Shotgun Context

# Technical Details

## Requirements

### Python
### PySide

## Logging

## Developer notes

### Photoshop API

#### Examples

### Debugging

## Environment Variables

## Transitioning from the previous integration (`tk-photoshop`)
