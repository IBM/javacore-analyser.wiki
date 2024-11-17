Javacores produced by IBM Java 8 and above are supported.
If javcores are in an archived, they need to be packed into one of the supported archive formats:
* zip
* gz
* bz2
* lzma
* 7z  

The archive needs to contain at least one javacore for the processing to be successful. 
At least two javacores are required for performance number, like CPU consumption, to be calculated. If only one javacore is provided, performance data will not be calculated, and verbose gc files will not be processed. 

Note that although WAIT2 will calculate performance numbers for as few as two javacores, the confidence level of this result will be low. We recommend at least 20 javacores to be present in the input file for a statistically significant output.

The javacores are required to be consecutive, Javacore Analyser does not support javacore sets where the java process was restarted in between javacores.

zOS javacores are not supported.

When processing verbose gc logs, only collection that occurred between the timestamps of the first and last javacore in the input data set are considered.
