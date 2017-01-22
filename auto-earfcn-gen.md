###Contents
* [EARFCNs for SRX and non-SRX combos](#automatic-calculation-if-earfcnssrx-or-non-srx-for-lte-cells)
* [Giving band/bandwidth info](#how-to-give-band-and-bandwidth-info-and-run-the-script)
* [sample input](#sample-input)
* [sample output](#sample-output)






##Automatic calculation if EARFCNs(SRX or non-SRX) for LTE cells
I have developed a Script in Python for calculating EARFCNs for any LTE Band and Bandwidth for both non-contiguous (non-srx) and contiguous(srx) combos. The purpose of developing this script is to avoid humanoid errors and save time  while finding any number of  EARFCN for any Band\Bandwidth  with SRX or non-SRX combos.  The script ensures that each EARFCN so calculated will not exceed the lower and upper frequency range for that particular band and also do not interfere with inta-band neighbor EARFCN if any. The script works for all the FDD and TDD LTE bands so far. 

##How to give Band and Bandwidth info and run the script?
*  It consists of [**EARFCN_Calculator_SRX_Non_SRX.py**](https://github.com/krishnaramb/LTE/blob/master/EARFCN_Calculator_SRX_Non_SRX.py)  and [**config.ini**](https://github.com/krishnaramb/LTE/blob/master/config.ini) files
*  The config.ini file consists of [NonSRX] and [SRX] heading followed by band/bandwidth pair values for each
*  Band/Bandwith combos provided under [NonSRX] heading will be used to calculate non-contiguous EARFCNs
*  Band/Bandwith combos provided under [SRX] heading will be used to calculate contiguous EARFCNs
*  Provide the  Lte Band in the Band row and list of Bandwidths in the Bandwidth row
*  The input parameters are scalable: Depending upon the required  number of Band/Bandwidth combos, rows for Band and corresponding Bandwidth could be added or removed from the config.ini file
*  Requirement: Python 2.7.6 or later is required for running the script
*  Put the config.ini file and  the script EARFCN_Calculator_SRX_Non_SRX.py in the same folder and simply run the script EARFCN_Calculator_SRX_Non_SRX.py from the command prompt 
*  Location of scripts can be found here.


###Sample Input
[[images/earfcn_1.png]]

###Sample Output
[[images/earfcn_2.png]]


