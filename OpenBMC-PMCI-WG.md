OpenBMC - PMCI - workgroup - To collaborate & implement the PMCI specifications in OpenBMC

## Meeting Information:
Weekly Sync-up Monday 3 PM to 4 PM IST (GMT +5:30), starting 10 Feb 2020

Skype Web App link --> https://meet.intel.com/richard.marian.thomaiyar/SGYKB3SS?sl=1      

Join by phone
+1(916)356-2663 (or your local bridge access #) Choose bridge 5.,,33945974# (Global) 		English (United States) 

Local dial in number https://dial.intel.com/?id=33945974
Conference ID: 33945974

## Minutes 2/10/2020
Attendees - Intel (Sumanth, Raja Sekar, Wiktor, Mansi, Arun, Richard, Iwona, Smriti). IBM (Deepak, Andrew)
1. Socket based / D-Bus approach. Plans? Looking for Component communications, not only for BMC to Host (BIOS)
Andrew: Currently exploring socket based approach. Currently alerting mechanism is not there. Socket based event based mechanism (2 types). Currently will be delayed. Ok to go ahead with D-Bus model approach (which provides a way to switch to Socket based approach).
2. Lib Core MCTP --> C / C++  (If socket based logic, then C code is not needed right?) --> 
Andrew: Still want libcoreMCTP in C for purpose of re-use. Ok to approach daemon in c++, with libcoremctp C.
Richard: Daemon being C++ & libcoreMCTP in C should be ok to start as many code can be reused.
Deepak: libpldm responder implemented in c, for the same reason.
3. What about smbus / PCIe (can we maintain C++)
Andrew: Preference is to have single library to include libMCTP & binding.
Deepak: What about long term?
Richard & Andrew: long term kernel based approach.

## Agenda 2/10/2020
### MCTP Related
1. Socket based / D-Bus approach.  Plans ?  Looking for Component communications, not only for BMC to Host (BIOS)
2. Lib Core MCTP --> C / C++  (If socket based logic, then C code is not needed right?) 
   What about smbus / PCIe  ( can we maintain in C++?)"
#### Feature based support
1. Bus owner / Device End point model ? 
Andrew: Root bus owner, bus owner & device endpoint all are needed. 
Richard: Smbus B.O is needed, and PCIe will be D.E (Iwona confirmed).
2. Discover of devices in MCTP ?
Andrew: want to support, not immediately.
Richard: From Intel we will be implementing this in first place.
3. Dynamic EID / Static / Both ?
Andrew: Not in near future. 
richard: 
4. Single / Multiple Network (Top most Bus owner needed?)
Andrew: Top most bus owner needed.
Richard: Not in immediate future.

5. Routing / Bridging support
Andrew: General plans, not immediate
Richard: Not immediate

6. Rate query / limit support ? 
Andrew: having some performance issues, hence looking in to this to do BTU increased size.
Richard: Not immediate

#### LibMCTP
1. Planning to support multiple message support (Interleaving)? (Code seems to support)
Andrew: Yes. 
2. Device endpoint --> Planning to support ERROR_NOT_READY / ERROR_INVALID_DATA for unsupported types 
Andrew: Won't dropping won't be enough
Richard:  
3. Timeout --> Currently it is not handled ? Planning ? 
Andrew: 
Richard: 
#### Control Commands
1. No commands currently implemented. Needed ? We want to implement all Bus owner discovery etc.
Andrew: libMCTP owning, spec, including control & binding.

Any other opens

