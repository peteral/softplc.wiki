> under construction

# Main application window

![](https://github.com/peteral/softplc/blob/master/softplc/images/overview.png)

The main window is split into two areas:

* **CPU list** on the left
* **CPU details** on the right

The File menu contains the expected standard items:

![](https://github.com/peteral/softplc/blob/master/softplc/images/menu-file.png)

* **New** - creates a new empty PLC
* **Save** - saves current configuration to disk
* **Save As...** - saves current config to a new file
* **Open** - opens a configuration file

Note - last opened / saved file is opened automatically at start of the application

## About dialog

![](https://github.com/peteral/softplc/blob/master/softplc/images/about-dialog.png)

The about dialog shows currently detected comminication tasks. This helps to verify protocols have been installed successfully.

# CPU Table

![](https://github.com/peteral/softplc/blob/master/softplc/images/table-cpus.png)

The CPU table shows the currently configured CPUs and presents means for their management.

Columns:

* **Name** - CPU name, just informational
* **Slot** - cpu slot, used for identification f.e. by network protocols
* **Mode** - Current mode, one of RUN, STOP, ERROR
* **Target [ms]** - target CPU cycle time (program execution pace)
* **Current [ms]** - average duration of last 10 program executions
* **Block size** - TODO
* **Max Conn** - TODO
* **Curr Conn** - TODO

The CPU table context menu has following items:

![](https://github.com/peteral/softplc/blob/master/softplc/images/context-menu-cpu.png)

* **Add** - adds a new CPU to the PLC
* **Delete** - deletes currently selected CPU from the PLC
* **Start CPU** - starts currently selected CPU
* **Stop CPU** - stops currently selected CPU
* **Start All** - starts all CPUs
* **Stop All** - stops all CPUs

# CPU Detail

The CPU detail information is split into multiple sections organized as tabs. The individual tabs are described in following sections.

## Memory configuration

![](https://github.com/peteral/softplc/blob/master/softplc/images/memory-config-table.png)

The **memory config** tab defines all memory areas available to the PLC. Only configured memory areas can be addressed by network protocols.

Columns:

* **Area** - this is the area code and first part of the address (see [Memory access](https://github.com/peteral/softplc/wiki/Memory-access))
* **Size** - the maximum addressable size in bytes

The context menu has following items:

![](https://github.com/peteral/softplc/blob/master/softplc/images/context-menu-memory-config.png)

* **Add** - adds a new table row
* **Add range** - shows the Add range dialog - see next paragraph
* **Remove** - removes currently selected row
* **Save snapshot** - not yet implemented
* **Load snapshot** - not yet implemented

### Add range dialog

![](https://github.com/peteral/softplc/blob/master/softplc/images/add-range-dialog.png)

The add range dialog simplifies adding multiple memory areas at once.

Creates memory areas Pn ... Pm where
* **P** = prefix
* **n** = range from
* **m** = range to

The size of all memory areas will be as configured in **Size** field.

## Program management

![](https://github.com/peteral/softplc/blob/master/softplc/images/program-table.png)

The program management window is used to define the JavaScript programs executed by the CPU.

![](https://github.com/peteral/softplc/blob/master/softplc/images/context-menu-program.png)

## Memory tables

![](https://github.com/peteral/softplc/blob/master/softplc/images/memory-tables-table.png)

![](https://github.com/peteral/softplc/blob/master/softplc/images/context-menu-memory-tables.png)

![](https://github.com/peteral/softplc/blob/master/softplc/images/context-menu-memory-variables.png)

## Error log

![](https://github.com/peteral/softplc/blob/master/softplc/images/errorlog-table.png)