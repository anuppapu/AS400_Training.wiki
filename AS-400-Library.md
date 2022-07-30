#  AS/400 Library
***

* A library is a system object that serves as a directory to other objects. 
* A Library is a collection of objects.
* Libraries provide a method for organizing objects.
* Libraries themselves are objects.
* QSYS is the only library that contains other library.
* QSYS is the root library where the entire user defined/ system defined library is created.
* When you logon the first library to be load is QSYS. The system library is loaded at the first time.

# Library Types
***
### 1. System library:
* All IBM supplied library e.g. QSYS, QHLPSYS, QUSRSYS…
* System library is the library that contains the objects that was created at the time OS400 was installed.
* System supplied libraries begin with the letter "Q" or "#".
* When you logon the first library to be load is QSYS. The system library is loaded at the first time.

### 2. Product Library: 
* Whenever IBM product is used it is added to the library automatically and is removed itself when the job completes.

### 3. Current Library: 
* Current library is the working library i.e. all the work done by you is stored in current library.
 `CHGCURLIB`

### 4. User Library: 
* created by the user.

# Library commands in AS400
***
* Display Library List (`DSPLIBL`) : To display all types of libraries
* Create Library (`CRTLIB`): command is used to create a library.
* Display library (`DSPLIB`) :It gives the information of all objects that resides in the library.
* Edit Library List (`EDTLIBL`)
* Add Library List Entry (`ADDLIBLE`)
* Work With Libraries Using PDM (`WRKLIBPDM)`

# Note : For one job max of 25 libraries can be defined.



