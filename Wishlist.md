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
Porting the plugin to GTK3 would allow many other ports:
- Gnome Shell
- Ubuntu (Unity)
- Cinnamon
- ...

Of course GTK2 compatibility should be kept, in order not to break existing plugins. I think this boils down to a bunch of `#ifdef` in the code.

<span style="font-size: 70%">
Note #1: there are implementations of original Multiload applet for Gnome Shell and Unity, that could be used as example.  
Note #2: starting from version 1.12, MATE has GTK3 support. XFCE panel will be based on GTK3 from version 4.14 onwards. Configure script for mate-panel and xfce4-panel should check that, and select the right version.
</span>

#### QT/other toolkits
Ideally should be possible minimize the amount of toolkit-dependent (read: GTK+) code, down to the bare minimum of:

1. a single container widget
2. drawing routines

This would open up a whole world of possibilities. Multiload-ng could then be ported to:
- KDE4 (Plasma 4)
- KDE Frameworks 5 (Plasma 5)
- LxQt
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

#### Builtin color themes
In addition to the already operating ability to load/save color themes, there should be a ready-to-use set of builtin color themes. User should be able to select one of these or *Custom theme* (current behavior).

Some of these color themes should follow well-known linux palettes (Tango, Solarized...), so users can feel at home whatever desktop they are using, right from the first launch of the plugin.  
Some of these color themes could be brand new themes created purposely for Multiload-ng.

#### Other UI tweaks
- Ability to show size an speed both in decimal (KB, MB, GB...) and binary (KiB, MiB, GiB...) units
- Ability to set plugin margins separately (top, bottom, left, right) instead of all at once

#### Tooltips on every control
Some controls in preferences do not have an associated tooltip. Some of them are self-explanatory, but for usability/accessibility sake every control should have its tooltip.


## Service improvements
Enhancements on the functionality side
#### New graphs
Implement other graphs. Some suggestions are:
- Battery
- Storage (free space, used space)
- "Parametric" graph, that draws the output of an user-defined command that outputs a number

#### Temperature graph improvements
Temperature graph is somewhat different from other graphs as it doesn't use libgtop to retrieve its data, but reads from a group of sysfs nodes. The existence of these nodes should be cheched at runtime, disabling temperature graph if its data source does not exist.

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


## Internal improvements
Things that are not visible to the user
#### Full separation of panel-specific code
At the present time, some of panel-specific code is located OUTSIDE the panel-specific directory (often in *Makefile.am* and *configure.ac*).  
Porting the plugin to a new panel then requires editing some existing files. This behavior should be fixed, every line of panel-specific code should reside in the suitable directory.

Every directory should have a separate *configure.ac* with necessary commands, and main *configure.ac* should loop over subdirectories and include whatever it finds. This applies also to *Makefile.am*.

#### Reduce CPU usage
As should be obvious, reducing update interval increases CPU usage, because more painting operations are performed every second. CPU usage increases to a point that is noticeable by the user. Efforts should be done to reduce CPU usage.

Preliminary analysis by me shows that most of CPU time (97% according to gprof) is spent into function **load_graph_update**. This is the function that contains all the drawing routines.  
Through profiling it should be possible to find the actual lines of code that take more time to execute, and then take necessary actions.