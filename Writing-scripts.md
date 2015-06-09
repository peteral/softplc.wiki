# Hello world

You can organize your code into multiple javascript files. They are compiled in the same order as defined in your program configuration. Please note that depending on your software structure order can be important.

The compilation is triggered with the Load to CPU... option of the program table context menu.

When the PLC is started function main is executed with the target CPU cycle time.

A simple hello world script example (main.js):

	main = function() {
		logger.info("Hello world...");
	}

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

The addressable memory can be accessed in two ways:

1. using the memory object (see API - memory)
2. using memory access expressions

Example using memory:

	main = function() {
		memory.write("M,W2", parseInt(memory.read("M,W2")) + 1);		
	}

Example using memory expressions:

	main = function() {
		${"M,W2"} = parseInt(${"M,W2"} + 1);		
	}

Comparison of both possibilities - using memory expressions creates prettier shorter code but it is no pure javascript. Therefore when using advanced javascript editors with syntax check you might be facing invalid error messages. Both possibilities are supported, the decision is more a personal preference.

# Symbolic memory access

There is no symbolic memory access implemented yet. You can use simple javascript solution in your scripts. However such symbols cannot be accessed in memory tables:

**symbolic.js**

	/**
	 * Provides symbolic access to memory
	 */
	function Symbolic() {
		this.mapping = {};
		
		this.add = function(symbol, address) {
			this.mapping[symbol] = address;
		}
		
		this.read = function(symbol) {
			var address = this.mapping[symbol];
			var value = memory.read(this.mapping[symbol]);
			logger.finest("Read " + symbol + " [" + address + "] = " + value)
			return value;
		}
		
		this.write = function(symbol, value) {
			var address = this.mapping[symbol];
			logger.finest("Write " + symbol + " [" + address + "] = " + value)
			memory.write(address, value);
		}
	}

**usage**

	var symbolic = new Symbolic();
	symbolic.add("var1", "DB1,W0");
	symbolic.write("var1", 20);

Proper symbolic memory access supported by memory tables is on the roadmap.

You can of course use local and global javascript variables to control your code. Storing data within memory area is only needed when it needs to be accessed by a network protocol.

# API

##logger

The **logger** is a [java.util.Logger](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html) (see link for API description) named **cpu.[slot]** where [slot] slot is the slot of the current PLC. 

See [logger configuration](https://github.com/peteral/softplc/wiki/Logger-configuration)


##memory

The **memory** object allows interaction with the addressable memory of current CPU.

Two methods are interesting for writing javascript function:
* **Object read(String address)** - reads variable from memory
* **void write(String address, Object value)** - writes variable to memory

Example:

	memory.write("M,W2", parseInt(memory.read("M,W2")) + 1);

