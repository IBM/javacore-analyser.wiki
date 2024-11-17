The **System resources utilization** section provides charts that visualise CPU consumption and garbage collector activity over time.

The **Garbage Collection Activity** chart shows all the garbage collections that happened between the time of the first and the last javacore in the data set. Garbage collections that happened before the first or after the last javacore generation time are not included.
* **Heap Usage** is the available Java heap memory over time, based on the garbage collection data from the verbose GC log files.
* **Total Heap** is the maximum size of the Java heap, configured by using the Xmx Java argument, expressed in megabytes. 