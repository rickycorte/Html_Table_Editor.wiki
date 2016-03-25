# Runtime Errors

This page is not complete, i'll add errors descriptions and more.

### `E0001`: Replace Error 
This error occurs when the app tries to replace table tags, but can't find the targetted one.

**Automated fix:** No
This error doesn't allow the app to correctly read the table.
 
#### Fix
In your file there is a missing tag, update the input file and the error should go away.

***
### `E0002`: Replace First Error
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
### `E0005`: Wrong table formatting



**Automated fix:** 
 
#### Fix

***
### `E0006`: Populate rows error



**Automated fix:** 
 
#### Fix

***
### `E0007`: Populate cells



**Automated fix:** 
 
#### Fix

***
### `E0008`: Cell read



**Automated fix:** 
 
#### Fix

***
### `E0009`: Layout not in the first line



**Automated fix:** 
 
#### Fix

***
### `E0010`: No file to read



**Automated fix:** 
 
#### Fix

***
### `E0011`: input file



**Automated fix:** 
 
#### Fix

***
### `E0012`: empty row



**Automated fix:** 
 
#### Fix

***
### `E0013`: layout = 0



**Automated fix:** 
 
#### Fix

***
### `E0014`: table formatting



**Automated fix:** 
 
#### Fix

***
### `E0015`: 



**Automated fix:** 
 
#### Fix

***
### `E0016`: file write error



**Automated fix:** 
 
#### Fix

***