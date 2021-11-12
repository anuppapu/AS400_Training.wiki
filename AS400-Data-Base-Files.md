# Physical file
***

* It is a file which. Contains the data in predefined structured format.
* A physical file contains one record format and one or more members.
* It‘s type PF.
* Maximum number of fields -> 8000. 
* Maximum no of key fields -> 120.
* Maximum no. of members that a single PF can have is 32,766
* Maximum size of a  member in a PF is 32,766 bytes
* Maximum length of a file name is 10 characters
* Maximum length of a record format name is 10 characters
* Maximum length of a field name is 10 characters

* `CRTPF `command is used to create physical file.

# Levels of entries in physical file
***
### 1. File level entries (optional):
UNIQUE, LIFO, FIFO, FCFO, REF are the keywords used at file level. 

* UNIQUE: It will not allow duplicate Key value records in the file.
* FIFO: The duplicate key records will retrieved in first in first out order.
* LIFO: The duplicate key records will retrieved in last in first out order.
* FCFO: The duplicate key records will retrieved in first changed first out order.
* REF: This keyword is used to specify the name of the file from which the fields are taking definition.   

### Record format level entries:      
* FORMAT:  To share the field specifications of a previously defined record format. `FORMAT (LIB-NAME / FILE-NAME)`
* TEXT: Description of the record format and it is used for     documentation purposes only. `TEXT (‘description’)`

### Field level entries: 
`ALIAS, ALWNULL, CCSID, CHECK, CHKMSGID, CMP, COLHDG, COMP, DATFMT, DATSEP, DFT, EDTCDE, EDTWRD, REFFLD, REFSHIFT, TEXT, TIMEFMT, TIMESEP, VALUES, VARLEN`

### Key field level entries: 
The field names used as key fields are specified. (`DESCEND, SIGNED, ABSVAL, UNSIGNED, ZONE, NOALTSEQ, DIGIT`)

# Valid Data Types
***

* A			Character
* P 			Packed decimal 
* S 			Zoned decimal 
* B 			Binary 
* F 			Floating point 
* H 			Hexadecimal 
* L 			Date 
* T 			Time
* Z 			Timestamp 

# Related Command`
***
* Create Physical File (`CRTPF`)    
* Change Physical File (`CHGPF`)
* Add Physical File members (`ADDPFM`)
* Display file description(`DSPFD`): It is used to display the details about the file.
* Display file field description(`DSPFFD`) : It is used for listing details about individual fields.     
* Reorganize physical file in `RGZPFM` : to reuse the deleted records of a file for future insert operation.  
* Record Selection (`RUNQRY`)    
* Insert Record (`UPDDTA`)  
* `DSPDBR `– used to list all the files, which are related to a PF. 
* `DSPOBJD `– used  to know library name, object name and the source PF where it is residing.


# Logical file  
***
* Logical file does not occupy any memory.
* One or more logical file can be derived from a single physical file.
* It simply contains the record selection definition from the physical file to which it refers.
* A logical file can contain up to 32 record formats.
* It selects records dynamically. It cannot exist without a physical file.
* We can filter the data with criteria by using select and omit command.
* A logical file does not contain any data but provides the ‘VIEWS’ of the data to satisfy end-user’s needs.      

### Types of Logical file
There are two types:
* Non-join logical file
  * Single record format Non-join logical file
  * Multiple record format Non-join logical file
* Join logical file  

### Levels of entries in Logical file   
* File-level entries (optional): (REFACCPTH, DYNSLT)    
* Record – level entries (PFILE)
* Field-level entries (optional)
* Key field –level entries (optional)
* Selection/Omission level entries (optional)    

# Join logical file   
* A join-logical file is a logical file that combines two or more PF. i.e. master + transactional record.
* A PF cannot be changed through a JLF.
* DFU cannot be used to display a JLF.
* Only one record format can be specified in a JLF.
* Commitment control cannot be used with a JLF.
* Key fields must be fields defined in the join record format and must be fields from the PRIMARY FILE.    

### Entries in join logical file:

* File-level entries (optional): (JDFTVAL)
* Record-level entries: (JFILE)
* join-level entries (JOIN, JFLD, JDUPSEQ)
* field–level entries (optional): (JREF, ALL, CONCAT, DYNSLT, RENAME, SST, TRNTBL)
* Key field –level entries (optional)
* Select and Omit field level entries. (Optional)    

### Related Command 
* Add Logical File Member (ADDLFM)
* Change Logical File (CHGLF)                                  

# Access path
* Access path describes the order in which records are to be read.
* Access paths can be kept on the system permanently (such as physical or logical file) or temporarily.
* OPNQRYF command may create a temporary access path for use one time, and then discard the access path.   

### Types of Access Path
* Arrival sequence access path
* Keyed sequence access path
  * This type of access path is updated in the contents of a key field is changed.   
                     
# WRKQRY 
***
* It acts as a query builder where we can make our query based on the options provided.
                                               
