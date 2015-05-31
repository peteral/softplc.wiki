# Hello world

You can organize your code into multiple javscript files. They are compiled in the same order as defined in your program configuration. Please note that depending on your software structure order can be important.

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

# Symbolic memory access

There is no symbolic memory access implemented yet. You can use simple javascript solution in your scripts. However such symbols cannot be accessed in memory tables:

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

# API

##logger

The logger is a [java.util.Logger](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Logger.html) (see link for API description) named **cpu.[slot]** where [slot] slot is the slot of the current PLC. 

See [logger configuration](https://github.com/peteral/softplc/wiki/Logger-configuration)


##memory
