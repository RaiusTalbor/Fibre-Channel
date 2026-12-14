# Commands for FOS 10 (Broadcom Switches)   
[Broadcom Fabric OS 10 Man Pages](https://techdocs.broadcom.com/us/en/fibre-channel-networking/fabric-os/fabric-os-commands/10-0-x.html)   
Broadom are the common used switch-type   

## First configuration   
``passwd`` ... set new password   

``ipaddrshow`` ... show IP configurations   
``ipaddrset`` ... set new IP addresss for management, interactive   

``switchname <name of switch>`` ... change switch name  

``tstimezone --interactive`` ... change time and time-zone interactivly   
``tsclockserver "<IP>"`` ... change IP for time server   
   
``switchdisable`` ... disable switch (for configuration) --> ports will go offline!   
``configure`` ... interactive, Fabric Parameters": y, DomainID, the rest often default   
``switchenable`` ... enable switch --> active   
   
``defzone --noaccess`` ... default zone mode when no configuration is active: no access (instead of full access)   
> [!NOTE]
> Don't forget to save configuration: ``cfgsave``
   
> [!WARNING]
> Connecting two switches will merge their configurations!

``fabricshow`` ... show all fabric members   
   
``history`` ... h possible too, show last commands    
   
## Aliases   
``switchshow`` ... show ports that are online --> search for correct WWPN of server / storage   
``nsshow`` ... show other devices, which are connected to switch   
   
``alicreate "<Alias / Name>", "<WWPN>"`` ... set an alias to a WWPN   
``alicreate "<Alias / Name>", "<WWPN>"; "<WWPN>"``   
   
``aliadd "<Alias>", "<WWPN>"`` ... add a WWPN to an existing alias, multiple possible too   
``aliremove "<Alias>", "<WWPN>"`` ... remove a WWPN from alias, multiple possible too   
``alishow "<Alias>"`` ... show WWPNs of an alias   

## Zones

``zonecreate "<zone name>", "<Alias1>; <Alias2>"`` ... create a zone, more aliases possible   

``cfgadd "<cfg name>", "<zone>"`` ... add zone to a configuration, when no name: current   
``cfgadd "<cfg name>", "<zone>; <zone2>"`` ... add multiple zones to an existing configuration   
   
``cfgcreate "<cfg name>", "<zone>"`` ... create a new configuration, never without zone   
``cfgcreate "<cfg name>", "<zone>; <zone2>"`` ... create a new configuration with multiple zones
   
## Configurations   
> [!NOTE]
> If you create a zone, it is stored inside "Defined Configuration" and is not active.      
> You have to add the zone to a configuration. Configurations are spanned across fabric.   
   
``cfgactvshow`` ... show active configuration name   
``cfgshow`` ... show all configurations      
   
``zoneobjectcopy "<config 1>", "<config 2>"`` ... copy zone configuration 1 and save it as configuration 2   
   
``cfgsave`` ... save all configurations, no single configuration not possible   
``cfgenable "<configuration>"`` ... take this configuration as active configuration, saves too --> have to use it after EVERY change   
> [!WARNING]
> will be abort all other transactions in fabric

``cfgtransabort`` ... abort all zoning changes made since last change  

``cfgdisable`` ... disable active configuration --> default configuration is now active   
``cfgclear`` ... remove all configurations (in Defined Configurations), important for new installation   
> [!NOTE]
> Don't forget to save the configuration: ``cfgsave``    

## Virtual Fabrics   
``fosconfig --enable vf`` ... enable virtual fabrics   
``lscfg --create <fabric ID>`` ... create a virtual fabric with this FID   
``lscfg --config <fabric ID> -port <port, port range>`` ... add this ports (8 or 8-15) to a virtual fabric   
``setcontext <FID>`` ... switch CLI to this virtual fabric to manage this virtual fabric   

## Example
### A new storage was added to the Fibre Channel network, new zoning, example with one fabric

1. ``switchshow`` ... show ports that are online --> search for correct WWPN of server / storage   
2. ``nsshow`` ... show other devices, which are connected to switch   
3. ``cfgactvshow`` ... show active configuration name  
4. ``alicreate "<Alias / Name>", "<WWPN>"`` ... set an alias to a WWPN 
5. ``zonecreate "<Alias1>", "<Alias2>"`` ... create a zone, more aliases possible  
6. ``zoneobjectcopy "<config 1>", "<config 2>"`` ... copy configuration 1 and save it as configuration 2   
7. ``cfgadd "<cfg name>", "<zone>; <zone2>"`` ... add multiple zones to an existing configuration   
8. ``cfgsave`` ... save all configurations, alone not possible   
9. ``cfgenable "<configuration>"`` ... take this configuration as active configuration, saves too --> have to use it after EVERY change   

> [!NOTE]
> Don't forget to do it for the storage AND server (all aliases)