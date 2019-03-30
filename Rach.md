###  Rach procedure
* **LTE RACH Process occurs when**
  - Initial access from RRC_IDLE
  - Initial access after radio link failure
  - HO requiring RACH procedure
  - DL data arrival during RRC_CONNECTED when Out-Of-Sync
    - E.g. when timing advance is needed for UE positioning
  - UL data arrival during RRC_CONNECTED when Out-Of-Sync
    - E.g. when UL synchronization status is " non-synchronized " or there are no PUCCH resources for SR available
  - RRC Connection Re-establishment procedure
* Two types of RACH process(Contention-based /-free)
* **Contention-based**
  - Same PRACH preamble from multiple UE reaches the NW
  - PRACH collision is called “Contention”
  - NW resolve these contention and It is called “Contention Resolution”
  - Typical “contention Based” PRACH Procedure
    - 1)UE->NW : RACH Preamble
    - 2)UE<-NW : Random Access Response
    - 3)UE->NW : L2/L3 message
    - 4)UE<-NW : message for contention resolution
