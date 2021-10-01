## Server 2019 
Edit the virtual machine so that the network adapter 1 is set to your LAN. 

## Host and Network Configuration 
Open Server 2019 on the ad01 system desktop. Go to Server Manager to begin the configuration changes. 

**Set the following:**
IP address: 10.0.5.5

Netmask: 255.255.255.0 

Gateway: 10.0.5.2 (Make sure fw01 is running) 

DNS: 10.0.5.2

Discoverable Option: If this shows up, select yes for the systems on your LAN. 

Time: Eastern 

Computer Name: ad01-morgan 

Reboot 

_Check to make sure your hostname has been set and you can ping google.com (whoami & ping commands)_

## Installing the ADDS Role 
Open Server Manager -> Manage Menu -> Select Add Roles and Features

Everything should be default configuration unless stated below: 

Select Active Directory Domain Services -> Add features. Pick Active Directory Domain Services 

Choose the restart destination server option and select yes on the confirmation dialog 

## Promotion 
Make sure the hostname has been set before continuing 

Create a new forest. Name it morgan.local, and enter a DSRM password. This is used to recover the directory in case of an error. 

## DNS Error 
An error is indicated during installation. Leave it because it is an internal domain. The installation will then take a few minutes and reboot. Then, log in as the Domain Administrator. 

## DNS Manager 
Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu. 

## Forward Lookup Zone - morgan.local 
Find & expand the forward lookup zone for your new domain. You should have an entry for ad01.morgan 

Now we can add an entry for fw01. From the DNS Manager, select New Host(A or AAAA) 

For host enter: fw01-morgan 
Fully qualified domain name should be: fw01-morgan.morgan.local 

IP address: 10.0.5.2 

Check the box: Update associated pointer (PTR) record 

You'll get a warning saying the PTR record cannot be created. Double click on the entry, uncheck the box, double click again, and recheck it. 

## Reverse DNS 
- Right-click on the Reverse Lookup Zones folder
- Create New Zone 
- check the Network ID box (the top one) and type in the network ID: 10.0.5

Create a new PTR record from the A record of fw01-morgan and ad01-morgan by unchecking the update PTR record check box and reapplying fw01's properties. 

The reverse DNS entry for fw01 and ad01 should be in the 5.0.10 reverse lookup zone. Refresh the view 

## Preparing wks01 to join your morgan.local
Open the IPv4 Properties 

Set wks01's preferred DNS server to 10.0.5.5 (ad01 address) 

You can now ping by hostname

## Joining WKS01 to your new domain 
Go to Control Panel -> System & Security -> System 
Under the System Properties click the change option to change the name. 

The Computer and Name/Domain Changes tab should open. Change the Computer-name to: wks01-morgan with a domain of morgan 

In the Windows Security Computer/Name/Domain Changes tab enter the name as: morgan.hanrahan-adm and enter a password 

Restart wks01 


