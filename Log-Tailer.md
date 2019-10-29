
Logtailer is a C# application to display log files from either a local file or a file on a remote system via SSH. 

It features :
* Display of local and remote logs ( using ssh with password or ppk files )
* Tailing of the log file
* User definition of logging schemes ( log4, custom etc )
* Filtering of lines based on log level ( debug, info, warn etc )
* Filtering of lines based on content ( regex )
* Automatic re-start detection
* Colour coding of log levels 

Screenshots.

1. An unfiltered log file
![main screen gui](https://github.com/russellnbrown/logtailer/blob/master/screenshots/unfilteredmain.PNG)

2. Filtered log file showing only 'Error' messages
![main screen gui](https://github.com/russellnbrown/logtailer/blob/master/screenshots/levelfilter.PNG)

3. Selection of a remote log file
![main screen gui](https://github.com/russellnbrown/logtailer/blob/master/screenshots/remoteselect.PNG)





