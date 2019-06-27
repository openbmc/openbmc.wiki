-------------------------------------------------------------------------------

 MOM ( 6/24/19)

Paul(Dell) proposed redfish telemetry https://www.dmtf.org/documents/redfish-spmf/redfish-telemetry-white-paper-010a

*  Can we leverage existing redfish spec for telemetry collections? 
*  Current redfish telemetry defines triggers and trigger actions. 
*  Software running outside can send redfish request to BMC to start collecting system telemetry and request data in the same format
*  Paul can share redfish mock-up for telemetry report 
*  Binary blobs:  Should they be used or we can use redfish telemetry collection? 
*  Once data is generated, we can define matric report generation 
*  The same scheme can be used to push and pull from BMC 
*  Can we propose "BMC subsystem metric" like BMC CPU, Memory and IO as a metric? 

**Meeting time** Tuesdays: 9:30 AM PST and 9:00 PM PST ( rotate bi-weekly)

-------------------------------------------------------------------------------

**Notes:**

(Joseph Reynolds 2019-06-12): I've added this to the Security Working Group agenda.  And I've decorated that agenda item with my notes, including: 
* I understand this is an application for https://en.wikipedia.org/wiki/Telemetry where the BMC collects data and sends it to an external telemetry server on the BMC’s management network.  For example, this could be done via `collectd` (https://collectd.org/) and use the cryptographic extensions of the `collectd` network plugin.
* Apply the CIA triad (https://en.wikipedia.org/wiki/CIA_triad) to the telemetry data stream:
* How important is it to authenticate that the telemetry data received came from the correct BMC?  For example, what if someone provided false data to the telemetry server or tampered with it (changed it) as it went across the network?  Or two different BMCs’ telemetry stream are not staying separate? 
* How important is it that the telemetry data arrive in a timely manner?  For example, what if it never arrives?
* How important is it that the telemetry data remain confidential?  For example, what if someone were to read it?

MOM ( 6/10/19 ) 

**Round Table -  Introduction and high-level expectations:**

Neeraj Ladkani, Sagar Dharia ( Microsoft) :
        To Create a generic framework that supports BMC FW and near real-time platform health. Support scenarios to debug unresponsive BMCs and interfaces  ( black box ). It should help debug unresponsive hosts  ( OS hangs, CPU IERRs, Memory uncorrectable errors, PCIe errors) 
	
Kun Yi ( Google): 
	A Service that can run on BMC as endpoint, provide real-time health reports by large automation systems 
	
Vijay Khemka ( Facebook ) :
	A Health monitoring demon that can read BMC health and post it outside BMC
	Highly configurable so that it can be suitable for most of the use cases and scenarios. 

Srinivas ( IBM ): 
	Platform Health monitoring 

Vishwa (IBM) : There was an interest in the group to handle the crash dump also as part of this framework, and Vishwa mentioned that it could be outside of this and can be plugged into the sas-report and ABRT standard crash reporting mechanisms. 
	Interested in hardware events like I2C recovery, FSI, spurious interrupts etc..
        Streaming the metrics given by OCC to external clients
        Health Monitoring daemon that can watch the flash wear and tear in addition to doing things that are being
        mentioned by others already.
	
Kisan  ( Cisco ):
	Would like event-driven telemetry that can help monitor internal platform events and expose over redfish 
	
Sivas ( IBM ) : 
	 how can we add these requirements for OpenBMC test framework ?

**Notes:**

	• Meeting time: Votes for PST time zone, next meeting time: Tuesday ( 06/25) 9:30 AM PST 
	• Need to create a wiki page for this track. 
	• Four sub-tracks 
	
		a. What to capture:
			i. BMC subsystem: CPU usage, memory usage, storage, Linux subsystem
			ii. Host subsystem: host CPU, Memory, GPU, IO, FPGA, Network, Sensors, OS subsystem, Thermal, Hardware subsystem
			
		b. How to capture: 
			 i. collectd sounds promising so far, supports third-party plugins. 
				□ Kun and Neeraj to provide an update in next meeting tradeoffs using collectd 
			
		c. Where to capture:
			i. Information can be in volatile memory ( Memory ) 
			ii. Critical information should be storage (SPI, EEPROM, SD, eMMC ) 
			
		d. How to retrieve:
			i. IPMI over LAN is not preferred due to security reasons. 
			Ii. plain text vs binary ? 
			iii. Redfish is preferred 
				□ Viswa to provide an update in next meeting if we can support exporting raw blobs over redfish. 
				
	• Configurability is very critical in solution so that it can be tailored for most needs. 
	• Should support OEM ways to do things so that it can be extended if required. 
	• Space requirements should be considered in the design for certain implementations. 
	• Should be aligned with security requirements.


Feel free to add if I missed capturing any specific details. 

Neeraj
