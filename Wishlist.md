This is the wishlist for Multiload-ng.

Things listed here are not Multiload-ng only because I didn't have the necessary time and/or knowledge.
Everything listed here will certainly be implemented sooner or later, either by me or by a keen contributor.
You are free to try implementing one of these features, or suggest another one.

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
- many others

Of course GTK2 compatibility should be kept, in order not to break existing plugins. I think this boils down to a bunch of `#ifdef` in the code.

Note #1: there are implementations of original Multiload applet for Gnome Shell and Unity, that could be used as example.  
Note #2: starting from version 1.12, MATE has GTK3 support. XFCE panel will be based on GTK3 from version 4.14 onwards. Configure script for mate-panel and xfce4-panel should check that, and select the right version.

#### QT/other toolkits
Ideally should be possible minimize the amount of toolkit-dependent (read: GTK+) code, down to the minimum of:
- a single container widget
- drawing routines

This would open up a whole world of possibilities. Multiload-ng could then be ported to:
- KDE4 (Plasma 4)
- KDE Frameworks 5 (Plasma 5)
- LxQt

## Cross-distro support
Aim to support as many Linux distros as possible. That means automatic generation of packages/installers/whatever for every distribution:
- DEB packages (Debian/Ubuntu/Mint)
- RPM packages (Fedora/Mandriva/Red Hat/OpenSUSE)
- ebuild script (Gentoo/Funtoo)
- PKGBUILD (Arch)

## Translations
Translation in other languages would be great. Translators are welcome!  
Note: there are original multiload plugins (for MATE, Unity, etc) that are very well localized, some strings (about 30% I think) are identical so they could be taken from there.

## UI Improvements
#### Split preferences in tabs
Preferences dialog is getting large, as more and more options are constantly added, and more are to come.  
Grouping them by type, and splitting into separate tabs, could allow to easily add one or more target-specific tabs (settings that apply only to a specific panel/implementation, see below)
#### Target-specific preferences
Some panels could allow some behaviors while other panels not. There should be a place (like an extra tab in Preferences dialog) where there additional settings should stay.

###### Standalone specific settings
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

... to be continued