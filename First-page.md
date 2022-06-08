### Log4me
A simple logger. You can install it via pip and import the package in your project.

`import log4me`

Init the class with a name and a directory. 
`log = log4me.Logger("ServerLog", "./log/")`

Create your first log!
`log.success("Connection", "Connection from ....")`

Output:
`2022-06-08 09:38:44.181813 [Connection] Connection from ....`
It will automatically write the file "log/ServerLog.log" and add the log.

There are:
info
success
warning
error
