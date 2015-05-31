The system uses standard java logging framework [java.util.logging](https://docs.oracle.com/javase/8/docs/api/java/util/logging/package-summary.html)

The logger configuration file is located under **C:\Users[current-user]\AppData\Local\Softplc\resources\logging.properties**

Interesting loggers:

1. cpu logger - syntax **cpu.[slot].level** - this logger is passed to javascript programs via api
2. communication logger - this logger is used by communication protocols
3. memory access logger - syntax **memory.[area].level** - this logger logs memory access (FINE = write, FINER = read)

Examples:

	cpu.1.level = CONFIG
	communication.level = INFO
	memory.DB92.level = INFO