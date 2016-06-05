This guide will explain the steps to port Multiload-ng to an unsupported panel.

I tried to make this process as easy as possible. Just follow these steps and (hopefully) you will have your multiload-ng running in your panel (as long your panel support external plugins!)

Actual steps may be different from panel to panel. You are encouraged to look at the source of other successful ports when you are in doubt. I suggest studying lxpanel plugin, the most simple and the one with fewer lines of code.

### Requirements
You are required to have:
- Working Autotools and gcc compiler - chances are that you already have these.  
    - In Debian/Ubuntu just execute in terminal: `sudo apt-get install build-essential`
    - Gentoo and other source-based distros have these by default
    - Other distros may have different behaviors. Please refer to the Wiki of your Linux distribution.
- Intermediate knowledge of C: pointers, callbacks, structures, etc.
- Little knowledge of GTK+
- Little knowledge of Makefile syntax
- Little knowledge of Autotools, in particular of AC_ macros (configure.ac)

Note: here I am assuming that the panel (and the plugins that already exist) is written in C. This is almost always true. Things are a little different if the panel is not written in C, in that case some parts of this guide could not be so helpful.

### Step 1: Find panel-specific documentation
This could take a while, depending on how much luck you have.  
You will have to get all the documentation that you can find about the panel and the plugin code.  
Here a quick list of places where you can search:
- If you are lucky enough, panel developers made a web page for this purpose (this is the case of LxPanel)
- Look into the documentation of the panel, e.g. subdirectory "doc" in the source or in installed content
- Look into the source of the panel: there is sometimes an "examples" subdirectory
- The examples can also be outside the source: just use Google to find examples or tutorials online
- Many panels ship with a "dummy" plugin, which is purposely simple and does nothing. It exists just to be examined.

Some examples:  
LxPanel: there is a web page written by panel developers, called [How to write plugins for LXPanel](http://wiki.lxde.org/en/How_to_write_plugins_for_LXPanel).  
MATE: developers mantain the [mate-university](https://github.com/mate-desktop/mate-university) repository at GitHub, containing full source of simple applets with commented code.

### Step 2: Find dependencies
You have to find any dependency needed to build an empty package. Track them down, we will need it later.  
They can be found in the documentation, if present, else you can usually find them in Makefile or configure script of the example source code.

At this point you should have sufficient elements to proceed to the actual plugin writing. Let's code!

### Step 3: Get Multiload-ng source code
- Using git: open terminal in a directory of your choice, and type `git clone https://github.com/udda/multiload-ng`
- Not using git: you can download a ZIP containing the source [here](https://github.com/udda/multiload-ng/archive/master.zip). Unpack in a directory of your choice.

### Step 4: Create an empty plugin
If you already found the source of an empty plugin for your panel, this step will take very little.
- Make a subdirectory in Multiload-ng with the name of the panel

...to be continued