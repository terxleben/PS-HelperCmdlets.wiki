Removes one or more user profiles from one or more computers. Default removes provided users from current computer.

Parameters:
* **UserName**: User name(s). Required.
* **ComputerName**: Computer name(s). Default = Current Computer.


Examples:

        Remove-Profile -UserName 'Jenkins' -ComputerName DC01,DC02
      
        Description:
        Removes the profile for Jenkins on DC01 and DC02