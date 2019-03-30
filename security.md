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
* It is eNB's task to cipher and decipher user plane packets between the Uu reference point and the S1/X2 reference
points
- [x] User plane data ciphering/deciphering shall take place inside the secure environment where the related keys are
stored.
- [x] The transport of user data over S1-U and X2-U shall be integrity, confidentially and replay-protected from
unauthorized parties. If this is to be accomplished by cryptographic means, clause 12 shall be applied except for
the Un interface between RN and DeNB.
