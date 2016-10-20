## Purpose:

This function will return back a PS Custom Object that will be used with all of the functions in the MultiLogv1 module.  It will also prepare/initialize any needed items for the script work.  For instance, if you opt for event log logging, this function will ensure that an event log exists to write to.

## Usage:
    Initialize-Log -ExecutingScriptName <string> -LogType<'LOGFILE'> 
              -LogFileName <string path & filename>

    Initialize-Log -ExecutingScriptName <string> -LogType<"CIRCULAR"> 
              -LogFileName <string path & filename>
              -ArchiveSize [int64] -ArchiveNumber [int]

    Initialize-Log -ExecutingScriptName <string> -LogType<"EVENT">
              -EventLogName <string> -EventLogRetention [int] -EventLogSize [int64]

## Details:

This function must be executed before any other of the functions in this module.  It's design to return back a PS custom object that contains all of the necessary details for any of the other functions to work.  In addition, depending on the type of log file being created, the script will perform some additional initialization.
   
### Log Type:  LOGFILE

This log type will create a simple ASCII log file at the location specified.   The PS Custom object returned will have the following:

          $LogObj = {                       
                       LogModuleName = <Either MultiLogv1 or the name passed into the function>
                       LogModuleVersion = <Version of the MultiLog version>
                       LogType = LOGFILE
                       IncludeDateTime = $True
                       OutScreen = $True
                       ExecutingScriptName = <Name passed into the function>
                     }

Notes to keep in mind:

* As with the other log types, be careful in changing any of the properties of the Log object after it's generated.  It's generally a good practice to initialize the object, make any needed changed immediately, then you can start using the other functions in the module.  The only exception to this rule is the -IncludeDatetime and - OutScreen parameters, which can be adjusted at any time.  

### Log Type:  CIRCULAR

This log type is similar to the LOGFILE version.  However, it will keep a number of the log files on disk depending on a specified files size and the number of archives specified.  The default number of archives to be kept is 10 and each one can grow to 1mb.  These defaults can be change when calling this function.  The function will return the following:

          $LogObj = {                       
                       LogModuleName = <Either MultiLogv1 or the name passed into the function>
                       LogModuleVersion = <Version of the MultiLog version>
                       LogType = CIRCULAR
                       IncludeDateTime = $True
                       OutScreen = $True
                       ExecutingScriptName = <Name passed into the function>
                       ArchiveNumber = <10 or the number passed into the function>
                       ArchiveSize = <1mb or the number passed into the function>
                     }

Notes to keep in mind:

* As with the other log types, be careful in changing any of the properties of the Log object after it's generated.  It's generally a good practice to initialize the object, make any needed changed immediately, then you can start using the other functions in the module.  The only exception to this rule is the -IncludeDatetime and - OutScreen parameters, which can be adjusted at any time. 

### Log Type:  EVENT

This log type will write to the Event Log.  By default it will create a new custom Event Log called "MultiLogv1".  This can be changed by specifying an existing Event Log like "Application", or you can use another custom log name.  To modify the name of the Event Log, simply supply a string to the -EventLogName parameter.  Other items that can be changed is the number of days the events will be kept (EventRetention flag, default 30) and the size the Event Log can grow to before older information is overwritten (EventLogSize, default 1mb.)  The function will return the following:

          $LogObj = {                       
                       LogModuleName = <Either MultiLogv1 or the name passed into the function>
                       LogModuleVersion = <Version of the MultiLog version>
                       LogType = CIRCULAR
                       IncludeDateTime = $True
                       OutScreen = $True
                       ExecutingScriptName = <Name passed into the function>
                       EventModuleName = <'MultiLogv1' or the name passed into the function>
                       EventRetention = <30 days or the number passed into the function>
                       EventLogSize = <1mb or the number passed into the function>
                     }

Several notes to keep in mind when using this log type:

* IncludeDateTime parameter has no affect as the Event Log will automatically record this information in the event log record.  Unlike the other file types, the script will not prepend the date/time stamp to the message.

* You MUST be an administrator on the server to create a new Event Log or a new source to an existing Event Log.  This script will produce an error if are not an administrator. 

* As with the other log types, be careful in changing any of the properties of the Log object after it's generated.  It's generally a good practice to initialize the object, make any needed changed immediately, then you can start using the other functions in the module.  The only exception to this rule is the -IncludeDatetime and - OutScreen parameters, which can be adjusted at any time. 