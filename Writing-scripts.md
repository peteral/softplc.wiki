# Hello world

You can organize your code into multiple javascript files. They are compiled in the same order as defined in your program configuration. Please note that depending on your software structure order can be important.

The compilation is triggered with the Load to CPU... option of the program table context menu.

When the PLC is started function main is executed with the target CPU cycle time.

A simple hello world script example (main.js):

```javascript
main = function() {
	logger.info("Hello world...");
}
```

The log file contains following output (C:\Users\[current-user]\AppData\Local\Softplc\app\softplc.log.0):

	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...
	[11:27:04] [cpu.1] Hello world...


# Accessing memory

The addressable memory can be accessed by using the memory object (see API - memory):

```javascript
main = function() {
	memory.write("M,W2", parseInt(memory.read("M,W2")) + 1);		
}
```

# Symbolic memory access

Symbolic memory access is available. Just define the symbols in the CPU symbol table and then use symbol names instead of the addresses:

```javascript
main = function() {
	memory.write("counter", memory.read("counter") + 1);		
}
```

# API

##logger

The **logger** object is a [java.util.Logger](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html) (see link for API description) named **cpu.[slot]** where [slot] slot is the slot of the current PLC. 

See [logger configuration](https://github.com/peteral/softplc/wiki/Logger-configuration)


##memory

The **memory** object allows interaction with the addressable memory of current CPU.

Methods are interesting for writing javascript function:
* **Object read(String address)** - reads variable from memory, the result is converted according to the data type used in the address string
* **void write(String address, Object value)** - writes variable to memory, the value must be convertable to the data type requested in the address string
* **void parse(String address, String value)** - writes variable to memory, parses value string based on data type in the address string

Example:

```javascript
memory.write("M,W2", parseInt(memory.read("M,W2")) + 1);
var x = memory.read("M,W2");
memory.parse("M,W2", "20");
```


