Sends and ARP request to a specified IP address. Useful for identifying MACs or silent devices sitting on an IP. 

Note: This should generally only be used from a computer with a NIC on the LAN of the IP you're sending the request to, otherwise you'll just get the results of your routing infrastructure which is likely not ideal.

Parameters:
* **DstIPAddress**: Destination IP address to send an ARP for. Required.
* **SrcIPAddress**: Source IP address to send in the ARP request. May not always work. Optional.


Examples:

        Send-ARP -DstIpAddress 192.168.1.10

        Description:
        Returns an object with IP address, Physical (MAC) address, ARP status (True/False), and Description if an error occured.
        
        Output:
        IpAddress      PhysicalAddress   ArpSuccess Description
        ---------      ---------------   ---------- -----------
        192.168.11.10 AA:BC:DE:23:88:F1       True