# Debugging

## Debugging the installed extension 

If you have a problem with the installed extension, then please create an issue here on GitHub.
For that it is useful to have information about the error.

### Console log

The console log contains all the debug information about all installed extensions. 
Please attach a filtered log to an issue:

1. Open the developer tools under `Help` > `Toggle Developer Tools`

    !["Open developer tools](res/dev_tools.png)

2. Filter the log for `catkin_tools`
   
    !["Filter logs](res/console.png)

3. Save the filtered log (right click + `Save as`) in a file and attach that:

    !["Save the logs](res/save_console.png)


### Tracing Information

The extension dumps some tracing information onto an `Output` panel on the `catkin_tools` page:

!["Save the trace output](res/output.png)

Please also attach this output to any issues.