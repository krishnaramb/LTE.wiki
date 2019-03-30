### security
* **what is user plane security?** 3GPP TS 33.401 version 10.5.0 Release 10

* **User plane** confidentiality protection shall be done at **PDCP** layer and is an operator option.
* Each **EPS Encryption Algorithm (EEA)** will be assigned a 4-bit identifier. Currently, the following values have been
defined for **NAS, RRC and UP ciphering:**
  - "00002" _EEA0 Null ciphering algorithm_
  - "00012" _128-EEA1 SNOW 3G based algorithm_
  - "00102" _128-EEA2 AES based algorithm_

* UEs and eNBs shall implement EEA0, 128-EEA1 and 128-EEA2 for both RRC signalling ciphering and UP ciphering.
* UEs and MMEs shall implement EEA0, 128-EEA1 and 128-EEA2 for NAS signalling ciphering.
* All NAS signaling messages except those explicitly listed in TS 24.301 [9] as exceptions shall be _integrity-protected_.
* All RRC signaling messages except those explicitly listed in TS 36.331 [21] as exceptions shall be _integrity-protected_
* **User plane packets between the eNB and the UE shall not be integrity protected on the Uu interface.**

### Requirements for handling User plane data for the eNB
- [x] It is eNB's task to cipher and decipher user plane packets between the Uu reference point and the S1/X2 reference
points
- [x] User plane data ciphering/deciphering shall take place inside the secure environment where the related keys are
stored.
- [x] The transport of user data over S1-U and X2-U shall be integrity, confidentially and replay-protected from
unauthorized parties. If this is to be accomplished by cryptographic means, clause 12 shall be applied except for
the Un interface between RN and DeNB.
* NOTE: The use of cryptographic protection on S1-U and X2-U is an operator's decision. In case the eNB has been
placed in a physically secured environment then the 'secure environment' may include other nodes and
links beside the eNB.

### Authentication and key agreement (AKA procedure)
* EPS AKA is the authentication and key agreement procedure that shall be used over E-UTRAN
* **EPS AKA shall produce keying material forming a basis for user plane (UP), RRC, and NAS ciphering keys as well as
RRC and NAS integrity protection keys.**
  - NOTE 2: Key derivation requirements of AS and NAS keys can be found in subclause 7.2.1.
* The MME sends to the USIM via ME the random challenge RAND and an authentication token AUTN for network
authentication from the selected authentication vector
*  It also includes a KSIASME for the ME which will be used to
identify the KASME (and further keys derived from the KASME) that results from the EPS AKA procedure.
* At receipt of this message, the USIM shall verify the freshness of the authentication vector by checking whether AUTN
can be accepted as described in TS 33.102[4]. If so, the USIM computes a response RES.
* USIM shall compute CK and IK which are sent to the ME.
*  If the USIM computes a Kc (i.e. GPRS Kc) from CK and IK using conversion function c3
as described in TS 33.102 [4], and sends it to the ME, then the ME shall ignore such GPRS Kc and not store the GPRS
Kc on USIM or in ME.
* If the verification fails, the USIM indicates to the ME the reason for failure and in the case of a
synchronisation failure passes the AUTS parameter (see TS 33.102 [4]).
* An ME accessing E-UTRAN shall check during authentication that the **"separation bit"** in the AMF field of AUTN is
set to 1. The "separation bit" is bit 0 of the AMF field of AUTN.
* UE shall respond with User authentication response message including RES in case of successful AUTN verification
and successful AMF verification as described above.
*  In this case the ME shall compute KASME from CK, IK, and
serving network's identity (SN id) using the KDF as specified in Annex A.
* SN id binding implicitly authenticates the
serving network's identity when the derived keys from KASME are successfully used

* Otherwise UE shall send an authentication failure message with a CAUSE value indicating the reason for failure.
* In case of a synchronisation failure of AUTN (as described in TS 33.102 [4]), the UE also includes AUTS that was
provided by the USIM.
* Upon receipt of an authentication failure message, the MME may initiate further identity
requests and authentications towards the UE. (see TS 24.301 [9]).

* The MME checks that the RES equals XRES. If so the authentication is successful. If not, depending on type of identity
used by the UE in the initial NAS message, the MME may initiate further identity requests or send an authentication
reject message towards the UE (see TS 24.301 [9]).

* The following keys are shared between UE and HSS during EPS AKA procedure.
  - **K** is the permanent key stored on the USIM on a UICC and in the Authentication Centre AuC.
  - **CK, IK** is the pair of keys derived in the AuC and on the USIM during an AKA run. CK, IK shall be handled
differently depending on whether they are used in an EPS security context or a legacy security context, as
described in subclause 6.1.2.

* As a result of the authentication and key agreement, an intermediate key KASME shall be shared between UE and MME
i.e. the ASME for EPS.
![auth success](images/auth_succ.JPG)
