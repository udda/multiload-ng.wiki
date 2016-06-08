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

... to be continued