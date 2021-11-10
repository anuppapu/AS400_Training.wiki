# Source physical file
* Source physical file is a file which contains the sources of different types of objects.
* There can be up to 32767 members. 
* Source physical file is an object. But the source member is not an object. When we compile the member, the object is created for that source.
* System default length of Source physical file 92
* Recommended length of Source physical file 112

**Note: If we are copying the source code from one source file of length 112, we must assure that the target source file must be of length 112, else the source code will be truncated.

# Related commands:
* Create Source Physical file `CRTSRCPF FILE(DEMOLIB/QRPGLESRC) RCDLEN(112) TEXT('SOURCE PHYSICAL FILE')`
* Display File Description (`DSPFD`)
