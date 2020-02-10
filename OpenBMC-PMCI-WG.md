OpenBMC - PMCI - workgroup - To collaborate & implement the PMCI specifications in OpenBMC

## Meeting Information:
Weekly Sync-up Monday 3 PM to 4 PM IST (GMT +5:30), starting 10 Feb 2020

Skype Web App link --> https://meet.intel.com/richard.marian.thomaiyar/SGYKB3SS?sl=1      

Join by phone
+1(916)356-2663 (or your local bridge access #) Choose bridge 5.,,33945974# (Global) 		English (United States) 

Local dial in number https://dial.intel.com/?id=33945974
Conference ID: 33945974

## Minutes 2/10/2020


## Agenda 2/10/2020
1. Socket based / D-Bus approach.  Plans ?  Looking for Component communications, not only for BMC to Host (BIOS)
2. Lib Core MCTP --> C / C++  (If socket based logic, then C code is not needed right?) 
   What about smbus / PCIe  ( can we maintain in C++?)"
### Feature based support
1. Bus owner / Device End point model ? 
2. Discover of devices in MCTP ? 
3. Dynamic EID / Static / Both ?
4. Single / Multiple Network (Top most Bus owner needed?)
5. Routing / Bridging support
6. Rate query / limit support ? 
### Core MCTP
1. Planning to support multiple message support (Interleaving)? (Code seems to support)
2. Device endpoint --> Planning to support ERROR_NOT_READY / ERROR_INVALID_DATA for unsupported types 
3. Timeout --> Currently it is not handled ? Planning ? 
### Control Commands
1. No commands currently implemented. Needed ? We want to implement all Bus owner discovery etc.

Any other opens

