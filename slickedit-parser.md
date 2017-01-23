#Contents
* [Defintion](#definition)




##Definiton
I have developed a parser which will take a parent project directory as input and program will walk inside the directory recursively and constructs full path of all files that are inside  given components. The full path of these (.c , .cpp and .h) files will be written  in the _**vpj file**_ which the slickedit makes while creating a project. This file is used by the  editor to the for tagging each functions so debugging effort will  be much simplified. The code can be found [**here.**](https://github.com/krishnaramb/LTE/blob/master/slickeditModemVpj_Parser.py)