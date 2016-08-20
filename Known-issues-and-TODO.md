This page contains all known issues and things to do.

## Fix network interfaces detection logic
Network interfaces detecting logic must be changed, because sometimes it lists the wrong interfaces. For example:
* lists *mon0* interface, created by airmon-ng from physical interface (say *wlan0*) put in monitor mode. This has the same throughput as *wlan0*, so it should be hidden.
* doesn't list *lo* interface (loopback), making "local" traffic always zero.

Side note: manually enabling lo (loopback) resulted in random spikes in graph, reaching 150 MB/s. Why does that happen?
With loopback enabled, the autoscaler makes all other speeds very little in graph, often rendering as 0 pixels and making network graph unusable.


## Fix temperature source choose logic
The choice of which temperature to show among available sources is made by just simply selecting the hottest value.

This does not take in account the limits of each source (every source has a "warning" temp), so could happen that a source has exceeded its limit temperature (hottest in *relative* terms) but it's not shown because it's not the hottest in *absolute* terms.

Code that selects which temperature to show should be fixed.


## MATE plugin hardcoded lines
MATE plugin still contains a lot of hardcoded and duplicate code:
* settings gschema file **org.mate.panel.applet.multiload-ng.gschema.xml.in** should not exist at all. It contains all settings name, along with their type and default value. It's all duplicate code. This file should be generated at build time from existing code.
* some strings in mate/plugin.c (like the plugin name `org.mate.panel.applet.multiload-ng`) should be #defines in the code. Any file that uses those lines should be generated at build time from these constants.


## Full separation of panel-specific code
At the present time, some of panel-specific code is located OUTSIDE the panel-specific directory (often in *Makefile.am* and *configure.ac*).  
Porting the plugin to a new panel then requires editing some existing files. This behavior should be fixed, every line of panel-specific code should reside in the suitable directory.

Main *configure.ac* should loop over subdirectories and include every *configure.m4* it finds. This applies also to *Makefile.am*.


## Reduce CPU usage
As should be obvious, reducing update interval increases CPU usage, because more painting operations are performed every second. CPU usage increases to a point that is noticeable by the user. Efforts should be done to reduce CPU usage.

Preliminary analysis by me shows that most of CPU time (97% according to gprof) is spent into function **load_graph_update**. This is the function that contains all the drawing routines.  
Through profiling it should be possible to find the actual lines of code that take more time to execute, and then take necessary actions.


## Extend CPU scaling informations
When supported, CPU governor and current frequency are those of CPU0, that is the first CPU/core on multi CPU/multi core systems. This is nor optimal nor stated anywhere.


## Questionable existence of this page (sort of meta-TODO)
Shouldn't these entries be turned into open issues?