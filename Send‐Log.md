## Purpose:

This is a standard SMTP email function.  All parameters are required.

## Usage:

          Send-Log -SMTPServer <string> -LogPath <string> -EmailFrom <string> 
                   -EmailTo <comma delimited string> -EmailSubject <string>

## Details:

Pretty standard code here.  However, if you want to send to more than one person, simply supply a comma-delimited string to the -EmailTo parameter.  For example:  "john.doe@mankind.com, jane.doe@womankind.com"