# Fibre Channel
- connection method, own protocol
- for servers, storages
  - espacially SAN (storage Area Network)
- reliable, fast, but expensive and elaborate
  - good for storage or high data traffic
    - like connection from server to storage

- Connect clients to storage
  - Transport SCSI commands

## Ressources
[storage - How should I set up my Fibre Channel (FC) network? - Server Fault](https://serverfault.com/questions/390493/how-should-i-set-up-my-fibre-channel-fc-network) (excellent)   
[Fibre Channel – Wikipedia](https://de.wikipedia.org/wiki/Fibre_Channel)

## WWN
- World Wide Names
- Like MAC
- Unique address for a port on a device
## WWNN
- World Wide Node Name
## WWPN
- World wide port name
## ISL
- Cable to connect fc switches
- Inter Switch Link
- "Hot Plug"
## Alias
- Name to mask numbers
- Easier management
- Multiple WWNs or one
  - Better one, but multiple sometimes not bad
## Zone
- List of aliases that can see each other
- Typically set up a zone for each server containing all the HBAs and storage ports it will be able to see LUNs on
- As small as possible (one port to one port - Single Initiator)
  - Failing HBA could broadcast disruptive traffic --> productive interrupt too
## Fabric
- Switch or group of switches that are connected to each other
- No configuration needed, have to be physically
- Redundancy
  - Two switches --> two fabrics
    - Don't merge the fabrics! (no cable between them)
  - Each server one port to one fabric, other port to other fabric
  - One switch fails
    - Server can swap to other fabric (multipath driver do this - intelligent, so for pathing too)
  - Add new switches easily with new cables (ISL)
    - Join this fabric
    - "Hot Plug"
    - Attention because ISL can be bottleneck (almost never the switch)!
    - Upgrade Tip: save money with switch, that can add port blades (director switch)
## Virtual Fabric / VSAN
- Virtual switch in physical swicth
- Assign ports to a VSAN
- Like separated switches
- Pay attention to connections
  - By default to other switch :c
## HBA
- Host Bus Adapters
- Interface cards
- Link the host system to a fc network or device
## DomainID
- Brocade
- 1 to 239
- Unique number of switch inside a fabric --> for identification and communicatition