# Hello world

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