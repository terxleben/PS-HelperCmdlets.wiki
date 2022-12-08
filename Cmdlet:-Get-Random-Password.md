Password generator. Capable of generating secure strings or plaintext.

Parameters:
* **Length**: Password Length. Default = 18
* **NonAlphaNumericCount**: Number of Non/Alpha
* **AsPlainText**: True/False to return password as plain text. Default = SecureString

Examples:

        Example 1:
        Get-RandomPassword -Length 20 -NonAlphaNumericCount 10
      
        Description:
        Returns securestring, with a password of 20 characters long and 10 non-alphanumeric characters.

        Example 2:
        Get-RandomPassword -AsPlainText
      
        Description:
        Returns a plaintext, with a password of 18 characters long and 4 non-alphanumeric characters.