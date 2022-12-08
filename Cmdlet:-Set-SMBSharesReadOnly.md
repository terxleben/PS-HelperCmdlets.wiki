Sets all Non-Admin SMB shares of a computer to read only.

Note: Supports -WhatIf

Parameters:
* **ComputerName**: Computer name(s). Default = Current Computer.


Examples:

        Set-SMBSharesReadOnly -ComputerName 'Jenkins'
      
        Description:
        Sets all non-admin SMB shares to read only on computer Jenkins.