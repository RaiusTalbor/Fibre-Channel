# Commands for Cisco NX-OS (Cisco Switches)
[Cisco PDF Command Overview](https://www.cisco.com/c/dam/en/us/td/docs/switches/datacenter/nexus7000/sw/system-management/command/reference/n7k_sm_cmd_ref.pdf)

## General
``conf t`` ... configure terminal, to start configuration       
Tabbed commands are used in submenue    
``exit`` ... exit submenue   
``end`` ... for disable conf t    
VSAN-ID ... default 1; like DomainID; could be 1 to 4093

## Aliases

```
device-alias database
  device-alias name <Alias> pwwn <WWPN>
  no device-alias name <Alias>
device-alias commit
```
... create alias for WWPN   
... remove alias

```
fcalias name <Alias> vsan <vsan ID>
  member pwwn <WWPN1>
  member pwwn <WWPN2>
  no member pwwn <WWPN2>
```
... create alias vor WWPN1 and WWPN2   
... remove alias
... vsan ID optional

``show flogi database`` ... show connected devices    
``show device-alias database``    
``show fcalias vsan <vsan ID>`` ... show aliases of specific VSAN-ID (e.g. 1), vsan optional    

## Zones
```
zone name <Zone> vsan <vsan ID>
  member device-alias <Alias1>
  member fcalias <Alias2>
```
... add alias to zone (only one WWPN, for all VSANs)   
... add alias to zone (more than one alias possible, for one VSAN)
> [!NOTE]
> When not created yet, it will be created

```
zoneset name <Zoneset> vsan <vsan ID>
  member <Zone1>
  member <Zone2>
```
... add zone to current configuration

## Configuration

``zoneset clone <Zoneset1> <Zoneset2> vsan <vsan ID>`` ... copy zone configuration (as backup)

``show zoneset active vsan <vsan ID>`` ... show active configuration
``show zoneset vsan <vsan ID>`` ... show saved configurations

``zoneset activate name <Zoneset> vsan <vsan ID>`` ... define configuration as active configuration 

``copy running-config startup-config`` ... save current configuration persistant

``zoneset distribute full vsan <vsan ID>`` ... configuration and settings would be distributed to all switches
> [!NOTE]
> Otherwise, only the configuration itself would be distributed, not the aliases and zones.    
> Without, the switches would work like expected. But if the switch fails, which are used for the configurations, the alias names and zones won't be available too.

> [!NOTE]
> Would be distributed after next activation.

``no zoneset activate name <Zoneset> vsan <vsan ID>`` ... disable specifig zoneconfiguration

``clear zone database vsan <vsan ID>`` ... remove all configurations from switch

## Example
### A new storage was added to the Fibre Channel network, new zoning, example with one fabric

1. ``show zoneset active vsan <vsan ID>`` ... show active configuration
2. ``zoneset clone <Zoneset1> <Zoneset2> vsan <vsan ID>`` ... copy zone configuration (as backup)
3. ``show flogi database`` ... show connected devices   
4. ``show fcalias vsan <vsan ID>`` ... show aliases of specific VSAN-ID (e.g. 1), vsan optional
5. ``conf t`` ... enable configuration
6. Create alias
```
device-alias database
  device-alias name <Alias> pwwn <WWPN>
device-alias commit
```  
7. Add alias to zone
```
zone name <Zone> vsan <vsan ID>
  member device-alias <Alias1>
```
8. Add zone to current configuration
```
zoneset name <Zoneset> vsan <vsan ID>
  member <Zone1>
  member <Zone2>
```
9. ``zoneset distribute full vsan <vsan ID>`` ... configuration and settings would be distributed to all switches
10. ``zoneset activate name <Zoneset> vsan <vsan ID>`` ... define configuration as active configuration
11. ``copy running-config startup-config`` ... save current configuration persistant

> [!NOTE]
> Don't forget to do it for the storage AND server (all aliases)