## Purpose:
This function is purely optional. For LOGFILE and CIRCULAR log types, it will put a small ending section in the target log file.  For EVENT log types, it will simply create a Event Log entry with a simple completed line.

## Usage:

          Stop-Log -LogObject <Log Object>

## Details:

### For LOGFILE and CIRCULAR Logs:

The following will be added to log file when this is executed:

          ***************************************************************************************************
          Finished processing at [<date/time>].
          ***************************************************************************************************

### For EVENT Logs:

The following will be added to the Event Log entry:

          Finished processing [<ExecutingScriptName>].
