# Runtime Errors

This page is not complete, i'll add errors descriptions and more.

### `E0001`: No Replace
This error occurs when the app tries to replace table tags, but can't find the targetted one.

**Automated fix:** No
This error doesn't allow the app to correctly read the table.
 
#### Fix
In your file there is a missing tag, update the input file and the error should go away.

***
### `E0002`: No Replace First 
This error occurs when the app tries to replace the first occurence of a string, but can't find it in the whole input.

#### Important
This error **never** occurs because the common function ReplaceFirst is never used!

This error can occur if you edit the source.

**Automated fix:** No
 
#### Fix
Check tour input.
***
### `E0003`: Reduce OpenTag
This error occurs when the program attemps to remove the usless tags for reading the table data, but can't find the OpenTag.

**Automated fix:** No
 
#### Fix
In your input file there is a missing tag, update the input file and the error should go away.

***
### `E0004`: Reduce CloseTag
This error occurs when the program attemps to remove the usless tags for reading the table data, but can't find the CloseTag.

**Automated fix:** No
 
#### Fix
In your input file there is a missing tag, update the input file and the error should go away.

***
### `E0005`: Not A Table
The app was unable to read your input file due to missing table tags. 

**Automated fix:** No
 
#### Fix
The error will also show the first cause of failure that can be a E0001-4; check your input.

***
### `E0006`: Unable To Get Rows
The app was unable to read a row due to row specific issues.

**Automated fix:** No
 
#### Fix
Check your input.

***
### `E0007`: Unable To Read Rows
The app was unable to read a row content.

**Automated fix:** No
 
#### Fix
Check your input.

***
### `E0008`: Unable To Read Cell
ND

**Automated fix:** No
 
#### Fix
ND

***
### `E0009`: Not 1st Line Layout
ND

**Automated fix:** ND
 
#### Fix
ND
***
### `E0010`: No Output File
ND

**Automated fix:** No
 
#### Fix

***
### `E0011`: Input Is Not Readable
ND


**Automated fix:** No
 
#### Fix
ND
***
### `E0012`: Empty Row
The app can't find cells in a row.


**Automated fix:** Skipped
 
#### Fix
The app belives that you know what you're doing, and only warns you with this error.

No action is taken by the app.
***
### `E0013`: layout = 0



**Automated fix:** 
 
#### Fix

***
### `E0014`: Wrong Table Formatting
ND

**Automated fix:** No
 
#### Fix
ND
***
### `E0015`: Invalid Command
The command that you entered does not exist.

**Note:** commands are *case-sensitive*!

**Automated fix:** Yes
 
#### Fix
Command is skipped. No action requied.

***
### `E0016`: File Write Error
Can't write on an output file; one of the output file is in use, or the app doesn't have the rights to create files in the current folder.

**Automated fix:** No
 
#### Fix
Close the output files or move the app in a folder where it can write.
***