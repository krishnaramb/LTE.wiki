## RRC
* RRC Idle
* RRC Connected

##Signalling radio bearers
"Signalling Radio Bearers" (SRBs) are defined as Radio Bearers (RB) that are used only for the transmission of RRC
and NAS messages. There are three types of SRBs defined.

* SRB0
SRB0 is for RRC messages using the CCCH logical channel;
* SRB1
SRB1 is for RRC messages (which may include a piggybacked NAS message) as well as for NAS messages
prior to the establishment of SRB2, all using DCCH logical channel;
* SRB2
SRB2 is for RRC messages which include logged measurement information as well as for NAS messages, all
using DCCH logical channel. SRB2 has a lower-priority than SRB1 and is always configured by E-UTRAN after
security activation.

In downlink piggybacking of NAS messages is used only for one dependant (i.e. with joint success/ failure) procedure:
bearer establishment/ modification/ release.

In uplink NAS message piggybacking is used only for transferring the initial NAS message during connection setup.

NOTE: The NAS messages transferred via SRB2 are also contained in RRC messages, which however do not
include any RRC protocol control information.

Imp note:
* Once security is activated, all RRC messages on SRB1 and SRB2, including those containing NAS or non-3GPP
messages, are integrity protected and ciphered by PDCP. NAS independently applies integrity protection and ciphering
to the NAS messages.

## Services

### Services provided to upper layers
The RRC protocol offers the following services to upper layers:
* Broadcast of common control information;
* Notification of UEs in RRC_IDLE, e.g. about a terminating call, for ETWS, for CMAS;
* Transfer of dedicated control information, i.e. information for one specific UE.

### Services expected from lower layers
Following are the main services that RRC expects from lower layers
* PDCP: integrity protection and ciphering
* RLC: reliable and in-sequence transfer of information, without introducing duplicates and with support for
segmentation and concatenation.

Further details about the services provided by Packet Data Convergence Protocol layer (e.g. integrity and ciphering) are
provided in TS 36.323 [8]. The services provided by Radio Link Control layer (e.g. the RLC modes) are specified in TS
36.322 [7]. Further details about the services provided by Medium Access Control layer (e.g. the logical channels) are
provided in TS 36.321 [6]. The services provided by physical layer (e.g. the transport channels) are specified in TS
36.302 [3].

###Functions
The RRC protocol includes the following main functions:
* Broadcast of system information:
	* Including NAS common information;
	* Information applicable for UEs in RRC_IDLE, e.g. cell (re-)selection parameters, neighbouring cell
	  information and information (also) applicable for UEs in RRC_CONNECTED, e.g. common channel
	  configuration information.
	* Including ETWS notification, CMAS notification;
* RRC connection control:
	* Paging;
	* Establishment/ modification/ release of RRC connection, including e.g. assignment/ modification of UE
	  identity (C-RNTI), establishment/ modification/ release of SRB1 and SRB2, access class barring;
	* Radio configuration control including e.g. assignment/ modification of ARQ configuration, HARQ
	configuration, DRX configuration;
	* In case of CA, cell management including e.g. change of PCell, addition/ modification/ release of SCell(s)
	  and addition/modification/release of STAG(s);
	* **QoS** control including assignment/ modification of semi-persistent scheduling (SPS) configuration
	information for DL and UL, assignment/ modification of parameters for UL rate control in the UE, i.e.
	allocation of a priority and a prioritised bit rate (PBR) for each RB;
	
**NOTE: Random access is specified entirely in the MAC including initial transmission power estimation.**
