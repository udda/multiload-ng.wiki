This is the wishlist for Multiload-ng.

Everything listed here is not into Multiload-ng because I didn't have necessary time and/or knowledge.
These things will certainly be implemented sooner or later, either by me or by a keen contributor.

You are free to submit the code for these features, or suggest another one.


## Cross-desktop support
Aim to support as many desktop environments (and their panels) as possible.  

#### GTK2
GTK2-based panels are the easiest to port. This is because plugin itself is coded against GTK2.

*lxpanel*, *mate-panel* and *xfce4-panel* are all GTK2-based.

#### GTK3
Starting from v1.1.0, plugin fully supports GTK3. This allow to port to GTK3-based panels too.

`libappindicator` (Ubuntu Unity) port is in progress. However, this requires a large rewrite of core code: indicators are allowed to have only a label and an icon, so in order to draw over the indicator, the plugin must be entirely drawn over a GtkIcon. Currently plugin is made of nested widgets; this conversion to a single generic pixbuf is already planned (see below) so it's just a matter of time.

Gnome Shell and Cinnamon: Their applet architecture require them to be written in JavaScript. This makes almost impossible to port Multiload-ng to these panels, at least in its current state. I'm leaving those two in Wishlist because in the future someone will be able to write a wrapper or something similar. There is an indicator applet for both panels, so one can use libappindicator-based plugin when it will be ready.

Budgie Desktop panel is GTK3-based. It's applets are written in C. This port seems to be feasible.

#### QT/other toolkits
Ideally should be possible minimize the amount of toolkit-dependent (read: GTK+) code, down to the bare minimum of:

1. a single container widget
2. drawing routines

This would open up a whole world of possibilities. Multiload-ng could then be ported to:
- KDE4 (Plasma 4)
- KDE Frameworks 5 (Plasma 5)
- LxQt
- ...

#### External docks
Support to external docks would be nice too. I think that some of these doesn't use a widget toolkit, but rather primitive drawing routines; so implementation method could be different. Some external docks are:
- Cairo-Dock
- Avant Window Navigator
- DockbarX
- ...


## Cross-distro support
Aim to support as many Linux distros as possible. That means automatic generation of packages/installers/whatever for every distribution:
- DEB packages (Debian/Ubuntu/Mint)
- RPM packages (Fedora/Mandriva/Red Hat/OpenSUSE)
- ebuild script (Gentoo/Funtoo)
- PKGBUILD (Arch)
- ...


## Translations
Translation in other languages would be great. Translators are welcome!  
Note: there are original multiload plugins (for MATE, Unity, etc) that are very well localized, some strings (about 30% I think) are identical so they could be taken from there.


## UI Improvements
Enhancements on the usability side.

#### Split preferences in tabs
Preferences dialog is getting large, as more and more options are constantly added, and more are to come.  
Grouping them by type, and splitting into separate tabs, could allow to easily add one or more target-specific tabs (settings that apply only to a specific panel/implementation, see below)

Note: maybe at this point switching to Glade for preferences dialog could be a good idea. Current window creation logic consists of 300+ lines of code, it's hard to find a single control when needed.

#### Target-specific preferences
Some panels could allow some behaviors while other panels not. A place should exist (like an extra tab in Preferences dialog) where these additional settings could be placed in a clean manner.

These extra preferences should be coded in a new file in panel-specific directory. This file will be parsed at build time to create extra Preferences tab. This way the main code remains clean.

##### Standalone specific settings
I'll explain this looking at standalone window specific settings:
- show/hide window borders
- move window by dragging graph (useful if window borders are hidden)
- starting position/size
- resizable/fixed size
- transparency
- always on top

These just make no sense for other panels.

#### Graphical detailed tooltips
In GTK2 and GTK3, `GtkTooltip` can:
- contain plain text (this is the approach used in 'simple' tooltips)
- contain Pango-markup formatted text (this is the approach used in 'detailed' tooltips)
- embed any GtkWidget

Instead of just showing formatted text, Detailed tooltips could graphically represent information in a simpler, more visually appealing way.  
Informations will pack within a smaller area, in a less confusing way (incorporating e.g. pie charts, tables, icons/images...)

#### Builtin color schemes
In addition to the already operating ability to load/save color schemes, there should be a ready-to-use set of builtin color schemes. User should be able to select one of these or *Custom scheme* (current behavior).

Some of these color schemes should follow well-known linux palettes (Tango, Solarized...), so users can feel at home whatever desktop they are using, right from the first launch of the plugin.  
Some of these color schemes could be brand new schemes created purposely for Multiload-ng.

#### Tooltips on every control
Some controls in preferences do not have an associated tooltip. Some of them are self-explanatory, but for usability/accessibility sake every control should have its tooltip.

#### Info text
There could be some text placed next to every graph, or over them. This text should be optional for every graph, and could show short information about every graph (e.g. total CPU usage percent, or used RAM percent). Position, color, background and other parameters should be customizable (and part of color scheme too).

#### Other UI tweaks
- Ability to show size an speed both in decimal (KB, MB, GB...) and binary (KiB, MiB, GiB...) units
- Ability to set plugin margins separately (top, bottom, left, right) instead of all at once


## Service improvements
Enhancements on the functionality side
#### New graphs
Implement other graphs. Some suggestions are:
- Battery
- Storage (free space, used space)
- "Parametric" graph, that draws the output of an user-defined command that outputs a number

#### Temperature graph improvements
Temperature graph is somewhat different from other graphs as it doesn't use libgtop to retrieve its data, but reads from a group of sysfs nodes. The existence of these nodes should be checked at runtime, disabling temperature graph if its data source does not exist.

Also, the user should be able to choose which temperature to show in the graph, among the detected ones (the current behavior is to automatically select the hottest value).

There could be other sources too, e.g:
- HDD temp
- ATI/NVIDIA GPU temp
- ...

#### Command line arguments for standalone target
In addition to have its personal set of preferences, Multiload-ng standalone window could also have parameters passed by command line. They could override settings, and could make it possible to launch separate instances of the plugin with different configurations, or just test one setting without altering configuration files.

#### Graphs separation
In addition to panel-specific settings (as stated above, see *Target-specific preferences*), each graph could have the common settings made independent too: e.g. independent width, speed and double click action.  
This could allow, for example, to launch system monitor in a different tab (processes, network, etc), or completely different system monitors. based on which graph is clicked.

#### Graphs parametrization
Instead of have one graph per type, with hardcoded order, there could be the ability to reorder graphs and/or have more than one graph per type.

Each graph could have its parameters:
- CPU graph: which CPU to show in multi-core systems (or calculate the average)
- Temperature graph: which source (see above)
- ...

This switch to a object-oriented-like approach would require massive rewriting of core logic. Probably it will never be done (*if ain't broke, don't fix it*), but who knows.
