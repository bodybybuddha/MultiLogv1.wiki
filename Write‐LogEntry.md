## Purpose:

This is the main workhorse of the module.  It will perform the writing function to whatever log type has been configured.

## Usage:

    Write-LogEntry -LobObject <LogObject> -MessageType <String> -Message <String> 
                  -EventID <int32> -ByPassScreen

    MessageType parameter allowed message types: "ERROR", "WARNING", "INFORMATION", "SUCCESSAUDIT", "FAILUREAUDIT"

## Details:

This function should be pretty straightforward - it simply writes to whatever log file it's been pointed to via the LogObject parameter.

-EventID is not a mandatory parameter.  You can provide whatever number you wish here - but by default it will use 0.  Also any negative integer will be converted to positive.

##Formatting

Formatting will look slightly different depending on the log file target. 

###For files (regular and circular) 
Here is the format:

     [Date/Time][Message Type]Event Id: Message

For example:

     [9/30/2016 12:09:43 AM][INFORMATION  ]: Without Event ID
     [9/30/2016 12:09:43 AM][INFORMATION  ]: Event ID 1: With Event ID
     [9/30/2016 12:09:43 AM][WARNING      ]: Without Event ID
     [9/30/2016 12:09:43 AM][WARNING      ]: Event ID 2: With Event ID
     [9/30/2016 12:09:43 AM][ERROR        ]: Without Event ID
     [9/30/2016 12:09:43 AM][ERROR        ]: Event ID 1: With Event ID
     [9/30/2016 12:09:43 AM][SUCCESSAUDIT ]: Without Event ID
     [9/30/2016 12:09:43 AM][SUCCESSAUDIT ]: Event ID 3: With Event ID
     [9/30/2016 12:09:43 AM][FAILUREAUDIT ]: Without Event ID
     [9/30/2016 12:09:43 AM][FAILUREAUDIT ]: Event ID 2: With Event ID

Date/Time field will be omitted if the LogObject is set to do so.

###Event Log Files
As the event log contains separate fields for each entry, those fields will be populated based values passed into this function.  The Message value will be used as message in the event.