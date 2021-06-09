## Permissions
The JSON Generator for Splunk is installed by default with permissions set to
* write for admin role
* read for everyone

## Execution
1. Click on Apps, JSON Generator for Splunk
1. Choose Options
1. Clic Submit

### Options
* 2 different output formats: `JSON` or `log like`
* 2 different date format: `%Y/%m/%d %H:%M:%S` or `epoch` timestamp
* Customizable IP addresses for the first and last octet
* Simulated activity reduction for `weekends` and `night hours`
* Weighted lists of `problems`, `severity`, `categories` ...
* JSON format with **arrays** or **key-value pairs**, each of which being removed or added with check boxes
* Environment fields : _category_, _city_, _domain_, _ip_
* **Identity fields** : _firstname_, _lastname_, _origin_, _username_
* **Transaction fields** : _pid_, _ref_, _score_, _custom_ 

## Use as a search string
1. On the bottom right of the dahsboard, clic the magnifying lense : `save as a report to call with | savedsearch ...`
1. In the Search tab, use the search as you like:  rex, erex, spath ...
1. For `timechart`, there is a default hidden 'span=1s' - you may want to impose your own span

## Export Options
1. On the bottom right of the dashboard, clic the Export arrow
1. Select Raw Events for the format
1. Name the file with an extension : either `.json` or `.log`, depending on the previous options


