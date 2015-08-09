# Main application window

![](https://github.com/peteral/softplc/blob/develop/softplc/images/overview.png)

The main window is split into two areas:

* **CPU list** on the left
* **CPU details** on the right

The File menu contains the expected standard items:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/menu-file.png)

* **New** - creates a new empty PLC
* **Save** - saves current configuration to disk
* **Save As...** - saves current config to a new file
* **Open** - opens a configuration file

Note - last opened / saved file is opened automatically at start of the application

The View menu currently contains only one item:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/menu-view.png)

* **Always on top** - toggles the option to keep the application on top of all other windows


## About dialog

![](https://github.com/peteral/softplc/blob/develop/softplc/images/about-dialog.png)

The about dialog shows currently detected comminication tasks. This helps to verify protocols have been installed successfully.

# CPU Table

![](https://github.com/peteral/softplc/blob/develop/softplc/images/table-cpus.png)

The CPU table shows the currently configured CPUs and presents means for their management.

Columns:

* **Name** - CPU name, just informational
* **Slot** - cpu slot, used for identification f.e. by network protocols
* **Mode** - Current mode, one of RUN, STOP, ERROR
* **Target [ms]** - target CPU cycle time (program execution pace)
* **Current [ms]** - average duration of last 10 program executions
* **Block size** - TODO
* **Max Conn** - TODO
* **Curr Conn** - Number of curretly open connections to this CPU. Set to 0 when CPU is stopped even if the connections might not time out yet.

The CPU table context menu has following items:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-cpu.png)

* **Add** - adds a new CPU to the PLC
* **Delete** - deletes currently selected CPU from the PLC
* **Start CPU** - starts currently selected CPU
* **Stop CPU** - stops currently selected CPU
* **Start All** - starts all CPUs
* **Stop All** - stops all CPUs

# CPU Detail

The CPU detail information is split into multiple sections organized as tabs. The individual tabs are described in following sections.


## Memory tables

![](https://github.com/peteral/softplc/blob/develop/softplc/images/memory-tables-table.png)

The memory tables allow CPU memory observation and manipulation. Wanna just test some variables in your scada system? Create memory area and a corresponding memory table, set the value and there you go. (Not completely so easy now - you need to add an empty main() function because the CPU needs to be running).

The left table lists all memory tables of this CPU, the right table shows the memory table selected on the left.

Note, that the data is only updated when the CPU is running...

Columns:

* **Variable** - address (see [Memory access](https://github.com/peteral/softplc/wiki/Memory-access)), you can also use symbols here (see symbol table)
* **Current** - current (last read) value from memory
* **New** - new walue to be written to CPU (values prefixed with "//" are not written - they are commented out). This helps when you want to write multiple data at once but not everything.

The left table context menu has following options:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-memory-tables.png)

* **Add** - adds a new memory table
* **Remove** - removes currently selected memory table

The right table has following context menu options:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-memory-variables.png)

* **Add** - Adds a new variable to the memory table
* **Remove** - Removes currently selected variable from the memory table
* **Read** - Reads whole table from memory once (only when CPU is running)
* **Write selected** - writes selected row to memory once (only when CPU is running)
* **Write all** - writes whole memory table to memory (you can comment out values you don't want to write)
* **Toggle Comment** - comments / uncomments current row
*  **Observe** - toggles automatic table updating from memory
* **Force** - toggles automatic value writing to memory

## Memory configuration

![](https://github.com/peteral/softplc/blob/develop/softplc/images/memory-config-table.png)

The **memory config** tab defines all memory areas available to the PLC. Only configured memory areas can be addressed by network protocols.

Columns:

* **Area** - this is the area code and first part of the address (see [Memory access](https://github.com/peteral/softplc/wiki/Memory-access))
* **Size** - the maximum addressable size in bytes

The context menu has following items:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-memory-config.png)

* **Add** - adds a new table row
* **Add range** - shows the Add range dialog - see next paragraph
* **Remove** - removes currently selected row

### Add range dialog

![](https://github.com/peteral/softplc/blob/develop/softplc/images/add-range-dialog.png)

The add range dialog simplifies adding multiple memory areas at once.

Creates memory areas Pn ... Pm where
* **P** = prefix
* **n** = range from
* **m** = range to

The size of all memory areas will be as configured in **Size** field.

## Memory snapshots

![](https://github.com/peteral/softplc/blob/develop/softplc/images/snapshots-table.png)

The **Snapshots** allows saving current cpu memory status to disk and restore it either on program start or on demand.

Columns:

* **Load on start** - when checked, then the snapshot will be loaded automatically on program start. When more than one entries are marked, then the first entry found is used, others ignored.
* **File** - location of the snapshot file

The context menu has following items:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-snapshots.png)

* **New...** - creates a new memory snapshot containing current memory contents
* **Overwrite** - overwrites selected files with current memory contents
* **Import...** - adds an existing snapshot file to the project
* **Load** - loads content of the snapshot file to cpu memory
* **Delete** - removes snapshot file from project (note - files are not remove on disk)
* **To absolute path** - converts file name to absolute path
* **To relative path** - converts file name to a path relative to the project configuration file
* **Reset memory** - resets the current cpu memory to zeros

## Program management

![](https://github.com/peteral/softplc/blob/develop/softplc/images/program-table.png)

The program management window is used to define the JavaScript programs executed by the CPU.
The script files are compiled / executed in the same order as defined in this table. The path can be either absolute or relative to the configuration file.

The program in the CPU is only updated when the software starts or the Load to CPU context menu item is clicked.

The context menu has following items:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-program.png)

* **Add...** - adds a new source file to the list using open file dialog. Multiple source files can be added at once.
* **Add main.js...** - creates a new source files containing empty main method and adds it to the program table
* **Remove** - removes selected source files
* **To absolute path** - converts source file path to absolute path
* **To relative path** - converts source file path to a path relative to the current configuration file
* **Move up** - moves the source file up the list
* **Move down** - moves the source file down the list
* **Load to CPU** - loads the current script files to CPU

## Symbol table

The symbol table allows to specify symbols (names) for addresses and then access memory via these names. This leads to more readable code which is not depending on specific addresses. The symbols can be used in memory tables and in scripts when using memory.read, memory.write and memory.parse commands.

![](https://github.com/peteral/softplc/blob/develop/softplc/images/symbol-table.png)

Columns:

* **Name** - name to be used in scripts and memory tables, should be unique. Non-unique is not checked, just the first symbol found is used.
* **Address** - address (see [Memory access](https://github.com/peteral/softplc/wiki/Memory-access))

The context menu has following options:

![](https://github.com/peteral/softplc/blob/develop/softplc/images/context-menu-symbol-table.png)

* **Add** - adds a new symbol table
* **Remove** - removes currently selected symbols

## Error log

![](https://github.com/peteral/softplc/blob/develop/softplc/images/errorlog-table.png)