In this lab, I installed and configured Linux DHCP services on my dhcp01.morgan.local. To do this I used PuTTy to connect to the DHCP server. I also had to configure the firewall to allow incoming DHCP requests. I had to make sure the IP is at the beginning of the range, domain, netmask, and gateway were all set up correctly. Then I looked at the DHCP logs and also provided a Wireshark screenshot showing the four key DHCP messages. 

BOOTP: provides bootstrap information that allows a client to contact a server for a download file. BOOTP uses UDP and is usually on port 67 or 68. The protocol is used to assign various parameters from a BOOTP server. BOOTP cannot be filtered on Wireshark. 

DHCP Relay Agent: 

DHCP Fingering:
