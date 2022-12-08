Retrieves logged on users of computer(s).

Parameters:
* **ComputerName**: Computer name(s). Default = Current Computer.


Example:

        Get-LoggedOnUser -ComputerName Server01, Server02 -UserName jsmith

        Description:
        Display if the user, jsmith, is logged into server01 and/or server02