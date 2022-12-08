Retrieves the uptime status of computer(s).

Parameters:
* **ComputerName**: Computer name(s). Default = Current Computer.


Examples:

        Get-Uptime -ComputerName DC01,DC02
      
        Description:
        Return the uptime for the computers.

        Output:
        ComputerName : Jenkins
        TotalDaysUp  : 26.8
        Days         : 26
        Hours        : 19
        Minutes      : 10
        BootTime     : 11/11/2022 2:03:53 AM