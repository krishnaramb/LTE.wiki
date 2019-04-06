### user plane security
* extracted from: 3GPP TS 33.401 version 10.5.0 Release 10

* **User plane** confidentiality protection shall be done at **PDCP** :heartpulse: layer and is an operator option.
* Each **EPS Encryption Algorithm (EEA)** will be assigned a 4-bit identifier. Currently, the following values have been
defined for **NAS, RRC and UP ciphering:**
  - "0000" _EEA0 Null ciphering algorithm_
  - "0001" _128-EEA1 SNOW 3G based algorithm_
  - "0010" _128-EEA2 AES based algorithm_

* **UEs and eNBs shall implement EEA0, 128-EEA1 and 128-EEA2 for both RRC signaling ciphering and UP ciphering** :heartpulse: :hibiscus::four_leaf_clover: as part of AS security.
* **UEs and MMEs shall implement EEA0, 128-EEA1 and 128-EEA2 for NAS signaling ciphering.**:rose:
* All NAS signaling messages except those explicitly listed in TS 24.301 [9] as exceptions shall be _integrity-protected_.
* All RRC signaling messages except those explicitly listed in TS 36.331 [21] as exceptions shall be _integrity-protected_
* **User plane packets between the eNB and the UE shall not be integrity protected on the Uu interface.** :punch::fire::revolving_hearts:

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

### Authentication and key agreement (AKA procedure) :rose::rose:
* EPS AKA is the authentication and key agreement procedure that shall be used over E-UTRAN
* **EPS AKA shall produce keying material forming a basis for user plane (UP), RRC, and NAS ciphering keys as well as
RRC and NAS integrity protection keys.** :punch: :punch:
  - NOTE 2: Key derivation requirements of AS and NAS keys can be found in subclause 7.2.1.


* **The MME sends to the USIM via ME the _random challenge RAND and an authentication token AUTN_ for network
authentication from the selected authentication vector** :gift_heart::hibiscus::four_leaf_clover:


*  **It also includes a _KSIASME_ for the ME which will be used to
identify the _KASME_ (and further keys derived from the KASME) that results from the _EPS AKA_ procedure.**

* **At receipt of this message, the USIM shall verify the _freshness of the authentication vector_ :palm_tree::herb: by checking whether _AUTN_
can be accepted as described in TS 33.102[4]**. **If so, the USIM computes a response _RES_**  


* **USIM shall compute _CK_ and _IK_ which are sent to the ME**:gift_heart::four_leaf_clover:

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

* **The following keys are shared between UE and HSS during EPS AKA procedure.** :punch: :rose:
  - **K** is the permanent key stored on the USIM on a UICC and in the Authentication Centre AuC.
  - **CK, IK** is the pair of keys derived in the **AuC** and on the **USIM** during an AKA run. CK, IK shall be handled
differently depending on whether they are used in an EPS security context or a legacy security context, as
described in subclause 6.1.2.

* As a result of the authentication and key agreement, _an intermediate key KASME shall be shared between UE and MME_ :revolving_hearts:
i.e. the ASME for EPS.
![auth success](images/auth_succ.JPG)


###  Distribution of authentication data from HSS to serving network
* The purpose of this procedure is to provide the MME with one or more EPS authentication vectors **(RAND, AUTN,
XRES, KASME)** :revolving_hearts: from the user's HE (HSS) to perform user authentication
*  Each EPS authentication vector can be used to authenticate the UE
* It is recommended that the MME fetch only one EPS authentication vector at a time as the need to perform
AKA runs has been reduced in EPS through the use of a more elaborate key hierarchy.
* In particular, service requests can be authenticated using a stored KASME without the need to perform AKA
![auth Distribution](images/dis_auth_vector_he.JPG)

* An EPS authentication vector is derived from the authentication vector defined in TS 33.102 [4] clause 6.3.2. To derive
the key KASME in the HE, the KDF as specified in Annex A is used which shall contain following mandatory input
parameters: **CK**, **IK** and **SN identity**.
* **If the Network Type equals E-UTRAN then the "separation bit" in the AMF field of AUTN shall be set to 1 to indicate
to the UE that the authentication vector is only usable for AKA in an EPS context**
* **If the "separation bit" is set to 0, the vector is usable in a non-EPS context only (e.g. GSM, UMTS)**
* **For authentication vectors with the "separation bit" set to 1, the secret keys CK and IK generated during AKA shall never leave the HSS.**
* _**The MME invokes the procedures by requesting authentication vectors from the HE (Home environment).**_
* The _authentication data request_ shall include the IMSI, the Serving Network identity i.e. MCC + MNC, and the
Network Type (i.e. E-UTRAN).
*  In the case of a synchronisation failure, the MME shall also include **RAND** and **AUTS**
* In this case the HE checks the AUTS parameter before sending new authentication vectors to the MME (see TS 33.102
[4]).
* **Upon the receipt of the authentication data request from the MME, the HE may have pre-computed the required
number of EPS authentication vectors and retrieve them from the HSS database or may compute them on demand**
* The HE sends an authentication response back to the MME that contains the requested information. If multiple EPS
authentication vectors had been requested then they are ordered based on their sequence numbers. The MME shall be
aware of the order of the EPS authentication vectors and shall use that the EPS authentication vectors in order


### User identification by a permanent identity
* The user identification mechanism should be invoked by the serving network whenever the user cannot be identified by
means of a **temporary identity (GUTI)**.
* In particular, it should be used when the serving network cannot retrieve the IMSI based on the GUTI by which the user identifies itself on the radio pat
* The mechanism described in figure 6.1.3-1 allows the identification of a user on the radio path by means of the
permanent subscriber identity (IMSI).
![identity_req](images/dis_auth_vector_he.JPG)
* The mechanism is initiated by the MME that requests the user to send its permanent identity. The user's response
contains the IMSI in **cleartext**. **This represents a breach in the provision of user identity confidentiality.**

### Distribution of IMSI and authentication data within one serving network domain
* The purpose of this procedure is to provide a newly visited MME with authentication data from a previously visited
MME within the same serving network domain.
![identity_req](images/dis_auth_vector_he.JPG)
* The procedure shall be invoked by the newly visited MMEn after the receipt of a Tracking Area update request from the
user wherein the user is identified by means of a temporary user identity GUTIo and the Tracking area identity TAIo
under the jurisdiction of a previously visited MMEo that belongs to the same serving network domain as the newly
visited MMEn
* The protocol steps are as follows:
  - The MMEn sends a message to the MMEo, this message contains GUTIo and the received TAU message.
  - The MMEo searches the user data in the database and checks the integrity protection on the TAU message.
 If the user is found and the integrity check succeeds, the MMEo shall send a response back that:
    - shall include the IMSI,
    - may include a number of unused EPS-authentication vectors ordered on a first-in / first-out basis, and
    - may include any EPS security contexts it holds
 The MMEo subsequently deletes the EPS-authentication vectors and any EPS security contexts which have been
sent.
   - If the user cannot be identified or the integrity check fails, then the MMEo shall send a response indicating that
the user identity cannot be retrieved.

* If the MMEn receives a response indicating that the user could not be identified, it shall initiate the user
identification procedure described in clause 6.1.3 during the Initial E-UTRAN Attach procedure, or it shall reject
the TAU Request message initiated by UE during the TAU procedure (see clause 4.4.4.3 in TS24.301[9]).

###  Key hierarchy in E-UTRAN
![key_hierarchy](images/key_hierarchy.JPG)
* The key hierarchy (see Figure 6.2-1) includes following keys: **KeNB**, **KNASint**, **KNASenc**, **KUPenc**, **KRRCint** and **KRRCenc**
  - **KeNB** is a key derived by ME and MME from KASME or by ME and target eNB.
* **Keys for NAS traffic:** :sparkling_heart:
  - **KNASint** is a key, which shall only be used for the protection of NAS traffic with a particular integrity algorithm
_This key is derived by ME and MME from **KASME**_, as well as an identifier for the integrity algorithm using the
KDF as specified in Annex A.
  - **KNASenc** is a key, which shall only be used for the protection of NAS traffic with a particular encryption
algorithm. _This key is derived by ME and MME from **KASME**_, as well as an identifier for the encryption
algorithm using the KDF as specified in Annex A.


* **Keys for UP traffic:** :punch: :fire: :cupid:
  - **KUPenc** is a key, which shall only be used for the protection of UP traffic with a particular encryption algorithm.
**This key is derived by ME and eNB from KeNB,** as well as an identifier for the encryption algorithm using the
KDF as specified in Annex A.
  - **KUPint** is a key, **which shall only be used for the protection of UP traffic between RN and DeNB with a
particular integrity algorithm.** :punch: **This key is derived by RN and DeNB from KeNB**, as well as an identifier for the
integrity algorithm using the KDF as specified in Annex A.

* **Keys for RRC traffic:**
  - **KRRCint** is a key, which shall only be used for the protection of RRC traffic with a particular integrity
algorithm. **KRRCint is derived by ME and eNB from KeNB**, as well as an identifier for the integrity algorithm
using the KDF as specified in Annex A.
  - **KRRCenc** is a key, which shall only be used for the protection of RRC traffic with a particular encryption
algorithm. **KRRCenc is derived by ME and eNB from KeNB** as well as an identifier for the encryption algorithm
using the KDF as specified in Annex A


* Intermediate keys:
  - **NH** is a key derived by ME and MME to provide forward security as described in clause 7.2.8.
  - **KeNB** is a key derived by ME and eNB when performing an horizontal or vertical key derivation as specified in
clause 7.2.8 using a KDF as specified in Annex A.
![identity_req](images/key_distribution.JPG)
![identity_req](images/key_distribution_me.JPG)
* As the figures 6.2-2 and 6.2-3 show, :hibiscus:**the length of KASME, KeNB and NH is 256 bits**, **256-bit NAS, UP and RRC keys are
always derived from KASME and KeNB respectively** :four_leaf_clover::cherry_blossom:
* **In case the encryption or integrity algorithm used to protect NAS,
UP or RRC requires a 128-bit key as input, the key is truncated and the 128 least significant bits are used**. Figures 6.2-2
and 6.2-3 illustrate the truncation to 128 bits keys.
