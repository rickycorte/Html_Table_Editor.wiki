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
The app was unable to read a cell due to missing cell tags.

**Automated fix:** No
 
#### Fix
Check your input.

***
### `E0009`: Not 1st Line Layout
The layout is not difined in the first line; The app detects that the considere line has no cells.

**Automated fix:** Yes
 
#### Fix
The first, not empty, line will be considered your layout.
***
### `E0010`: No Output File
The app was unable to create the requested output file. The output file is already opened in another app and can't be used or this app is trying to write on a "protected" folder witouth the write rights.

**Automated fix:** No

#### Fix
Clore the other apps that are using the output file. Grant the rights to this app to write in the folder that you chosed.

***
### `E0011`: Input Is Not Readable
The input file is missing, currupted, has a unreadable format of is just in use into another app.


**Automated fix:** No
 
#### Fix
Make sure the file has the proper extension, and also check your input path before proceding. If the file is open in another app close it.
***
### `E0012`: Empty Row
The app can't find cells in a row.


**Automated fix:** Skipped
 
#### Fix
The app belives that you know what you're doing, and only warns you with this error.

No action is taken by the app.
***
There is no error E0013
***
### `E0014`: Wrong Row Formatting
This is a generic error that appear when the app can't read a row.

**Automated fix:** No
 
#### Fix
Check yout input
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
### `E0017`: Too much parameters
The command needs more parameters to run.

**Automated fix:** Skipped

#### Fix
Check the command wiki to see the required parameters.
***
### `E0018`: Wrong sub-command
Wrong parametes, the app was unable to find a handler for your request.

**Automated fix:** Skipped

#### Fix
Check the command wiki to see the correct parameters.

***
### `E0019`: Clear table
You can't remove all the table, you must keep at least 1 row with 1 cell.

**Automated fix:** Skipped

#### Fix
None
***
### `E0020`: Out Of Table
The specified position is not in the table

**Automated fix:** Command aborted

#### Fix
Check your parameters and retry.
***
### `E0021`: Join myself
The two elements to join are the same, 

**Automated fix:** Command aborted

#### Fix
Supply two different element positions.
***