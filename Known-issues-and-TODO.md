This page contains all known issues and things to do.

### Fix network detecting logic
Network interfaces detecting logic must be changed, because sometimes it lists the wrong interfaces. For example:
* lists *mon0* interface, created by airmon-ng from physical interface (say *wlan0*) put in monitor mode. This has the same throughput as *wlan0*, so it should be hidden.
* doesn't list *lo* interface (loopback), making "local" traffic always zero.

Side note: manually enabling lo (loopback) resulted in random spikes in graph, reaching 150 MB/s. Why does that happen?
With loopback enabled, the autoscaler makes all other speeds very little in graph, often rendering as 0 pixels and making network graph unusable.

### MATE plugin hardcoded lines
MATE plugin still contains a lot of hardcoded and duplicate code:
* settings gschema file **org.mate.panel.applet.multiload-ng.gschema.xml.in** should not exist at all. It contains all settings name, along with their type and default value. It's all duplicate code. This file should be generated at build time from existing code.
* some strings in mate/plugin.c (like the plugin name `org.mate.panel.applet.multiload-ng`) should be #defines in the code. Any file that uses those lines should be generated at build time from these constants.