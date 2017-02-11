## Things to do

1. Random access procedure is becoming very interesting topic to me (after reading 3GPP TS 36.213). I want to cross verify the following in the UE logs

   ```
   1.  Physical non-synchronized random access procedure: Detection of a PDCCH witht the indicated RA-RNTI is attempted during
   a window controlled  by the higher layer. If detected, the corresponding PDSCH transport block is passed to higher
   layers. The higher layers parse the transport block and indicate the 20-bit UL_SCH grant to the physical layer.

  2. Random access response grant. The higher layer indicates the 20 bit UL-Grant t othe physical layer. This is referred to as
  Random access response grant in the physical layer, verify the following contents.
  3. From MSB to LSB
    - Hopping flag -1 bit
    - fixed size resource blocks asisgnemnt- 10 bits
    - truncated modulation and coding scheme- 4 bits
    - UL delay--1 bit
    - CQI request -1 bit

  ```












   ``
