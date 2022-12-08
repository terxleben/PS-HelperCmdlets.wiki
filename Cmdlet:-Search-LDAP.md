AD LDAP Searcher using the ADSISearcher built into windows. Does not rely on AD module, and can be significantly faster than aforementioned module.

Parameters:
* **Name**: Search Name. Searched on both SAMAccount & CN. Required.
* **Category**: Object type; User, Computer, or Group. Required.
* **SearchRoot**: Search Root for LDAP query. Default = Current Users Root

Note: to set a different search root, do the following:

        $SearchRoot = (New-Object System.DirectoryServices.DirectoryEntry)
        $SearchRoot.DirectoryName = "DC=ad,DC=example,DC=com"
        Search-LDAP -Name TestName -Category User -SearchRoot $SearchRoot

Examples:

        Example 1:
        Search-LDAP -Name "Contoso" -Category Computer
      
        Description:
        Returns an object with any computers with their displayname or sAMAccount being Contoso

        Example 2:
        Search-LDAP -Name "*Admin*" -Category User
      
        Description:
        Returns an object with any users with their displayname or sAMAccount containing 'Admin' anywhere within.
        Note this type of double wildcard query can be extremely expensive computationally on the LDAP server.