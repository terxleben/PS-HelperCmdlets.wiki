Retrieves the pending reboot status of computer(s).

Parameters:
* **ComputerName**: Computer name(s). Default = Current Computer.


Examples:

        Get-PendingReboot -ComputerName PAC-DC01, PAC-WIN1001
      
        Description:
        Check the computers PAC-DC01 and PAC-WIN1001 if there are any pending reboots.