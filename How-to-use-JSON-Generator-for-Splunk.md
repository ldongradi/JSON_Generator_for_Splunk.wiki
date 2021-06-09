## Permissions
The JSON Generator for Splunk is installed by default with permissions set to
* write for admin role
* read for everyone

## Launch the Dashboard
The options proposed in the form include :

2*  different output formats: JSON or log like
* 2 different date format: strptime (%Y/%m/%d %H:%M:%S) or epoch timestamp
* Customizable IP addresses for the first and last octet
* Simulated activity reduction for weekends and night hours
* Weighted lists of problems, severity, categories ...
* JSON format with arrays or key-value pairs, each of which being removed or added with check boxes
* Environment fields : category, city, domain, ip
* Identity fields : firstname, lastname, origin, username
* Transaction fields : pid, ref, score, custom
* firstnames, lastnames, usernames and city come from static csv lookup tables. 