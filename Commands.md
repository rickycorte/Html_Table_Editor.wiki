#Available Commands

### Before Reading
This page will list you all the commands with a simple scheme:

- `example <string> <int> (<string>)`: // This is the full comand sintax, this lists all the parameters; <type> is a required parameter of the specified type; (<type>) is an optional parameter.
   - `bazinga <int>`: a command description // this is a kind of first parameter. This means that you have to use the command `example bazinga <int>` to run it. The notation into the `[]` specifies what is that parameter.
       - `<int>`: parameter use // The function of the parameter
   - `sheldon <int> (<string>)`: another command description 
      - `<int>`: parameter use
      - `(<string>)` another parameter

**Note:** the wiki is written step-by-step during development so some commands will not be available immediately because before pushing updates I test the to see if they work fine.

### Commands Reference
**Note:** commands are *case-sensitive*! Don't forget this!

#### Test
- `test`: writes a green test message.

#### Tprops
- `Tprops`: display table properties such as columns/row numbers.

#### Add
- `add <string> (<unsigned>) (<unsigned>)`:
  - `row (<unsigned>)`: add a row in the table (contains cells)
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `erow (<unsigned>) `: add a row in the table (**not** contains cells)
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `col (<unsigned>)`: add a empty column to the table
     - `(<unsigned>)`: the position of the new column. If not set it will be added at the end of the table.

#### Remove
- `rm <string> (<unsigned>)`:
  - `rm row (<unsigned>)`: remove a row from the table
     - `(<unsigned>)`: number of the row to be removed 
  - `rm col (<unsigned>)`: remove a column from the table
     - `(<unsigned>)`: number of the column to be removed 

#### WriteRaw
- `WriteRaw`: create a file named: "cleandata.txt" and writes the current raw data. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the raw data will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

#### Quit
- `quit`: close the app. *This will not output anything!*