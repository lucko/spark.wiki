All commands require the `spark` permission.

The command `/tps` alone can be enabled with the `spark.tps` permission.

Note that `/sparkb`, `/sparkv`, and `/sparkc` must be used instead of `/spark` on BungeeCord, Velocity and Forge/Fabric client installations respectively. 

### Contents

* [/spark `profiler`](#spark-profiler)
* [/spark `tps`](#spark-tps)
* [/spark `tickmonitoring`](#spark-tickmonitoring)
* [/spark `heapsummary`](#spark-heapsummary)
* [/spark `heapdump`](#spark-heapdump)
* [/spark `activity`](#spark-activity)

___
#### `/spark profiler`
Starts a new CPU profiler operation.

**Arguments**
* `--info`
	* Prints information about the active profiler, if present.
* `--stop`
	* Ends the current profiling operation, uploads the resultant data, and returns a link to the viewer.
* `--cancel`
	* Cancels the current profiling operation, and discards any recorded data without uploading it.
* `--timeout <timeout>`
	* Specifies how long the profiler should run before automatically stopping. Measured in seconds.
	* If left unspecified, the profiler will run indefinitely, until it is stopped
* `--thread <thread name>`
	* Specifies the name of the thread to be profiled.
	* If left unspecified, the profiler will only sample the main "server thread".
	* The `*` character can be used in place of a name to mark that all threads should be profiled
* `--regex`
	* Specifies that the set of threads defined should be interpreted as regex patterns.
* `--combine-all`
	* Specifies that all threads should be combined into a single node.
* `--not-combined`
	* Specifies that threads from a pool should not be combined into a single node.
* `--interval <interval>`
	* Specifies the interval between samples. Measured in milliseconds.
	* Lower values will improve the accuracy of the results, but may result in server lag.
	* If left unspecified, a default interval of 10 milliseconds is used.
* `--only-ticks-over <tick length millis>`
	* Specifies that entries should only be included if they were part of a tick that took longer than the specified duration to execute.
* `--include-line-numbers`
	* Specifies that line numbers of method calls should be recorded and included in the profiler output.
___
#### `/spark tps`
Prints information about the servers TPS (ticks per second) rate.

**Permission**

`spark.tps`
___
#### `/spark healthreport`
Generates a health report for the server.

**Arguments**
* `--memory`
	* Specifies that additional information about the JVMs memory usage should be included

___
#### `/spark tickmonitoring`
Starts/stops the tick monitoring system.

**Arguments**
* `--threshold <percentage increase>`
	* Specifies the report threshold, measured as a percentage increase from the average tick duration.
* `--without-gc`
	* Specifies that GC notifications should not be shown.

___
#### `/spark heapsummary`
Creates a new memory (heap) dump summary, uploads the resultant data, and returns a link to the viewer.

**Arguments**
* `--run-gc-before`
	* Specifies that before recording data, spark should *suggest* that the system performs garbage collection.

___
#### `/spark heapdump`
Creates a new heapdump (.hprof snapshot) file and saves to the disk.

**Arguments**
* `--run-gc-before`
	* Specifies that before recording data, spark should *suggest* that the system performs garbage collection.
* `--include-non-live`
	* Specifies that "non-live" objects should be included. (objects that are not reachable from others)
* `--xz`
	* Compress the heap dump with LZMA2 (`.xz`) compression. (slower than gzip but a better compression ratio)
* `--lzma`
	* Compress the heap dump with LZMA (`.lzma`) compression. (prefer xz compression over this)
* `--gzip`
	* Compress the heap dump with gzip (`.gz`) compression. (faster than LZMA2 but a worse compression ratio)
___
#### `/spark activity`
Prints information about recent activity performed by the plugin.