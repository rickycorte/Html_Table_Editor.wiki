#Available Commands

### Before Reading
This page will list you all the commands with a simple scheme:

- `example <string> <int> (<string>)`: The is the generic command containing all the possible parameter.
   - `bazinga <int>`: a specific sub-command.
       - `<int>`: the kind of a required parameter.
   - `sheldon <int> (<string>)`: another sub-command .
      - `<int>`: the kind of the required parameter.
      - `(<string>)`: the kind of an optional parameter.

**Note:** the wiki is written step-by-step during development so some commands will not be available immediately because before pushing updates I test them to see if they work fine.

***

### Commands Reference
**Note:** commands are *case-sensitive*! Don't forget this!

#### Test
- `test`: writes a green test message.

#####Example commands:
- `test`: print a message.

***

#### Tprops
- `Tprops`: display table properties such as columns/row numbers.

#####Example commands:
- `Tprops`: print current table properties.

***


#### AutoOutput
- `autoput`: after every command the app runs "output" and "WriteRaw" commands.

#####Example commands:
- `autoput`: toggle the AutoOutput functionality.

***

#### Add
- `add <string> (<unsigned>)`:
  - `row (<unsigned>)`: add a row in the table (contains cells).
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `erow (<unsigned>) `: add a row in the table (**not** contains cells).
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `col (<unsigned>)`: add a empty column to the table.
     - `(<unsigned>)`: the position of the new column. If not set it will be added at the end of the table.

##### Notes:
- The unsigned parameter *can not* be greater than the table size!

#####Example commands:
- `add row 5`: insert an empty row (empry cells) at line 5.
- `add erow`: add a null row (no cells) at the end of the table.
- `add col 256`: insert a column at position 256.

***

#### Remove
- `rm <string> (<unsigned>)`:
  - `rm row (<unsigned>)`: remove a row from the table.
     - `(<unsigned>)`: number of the row to be removed. If not set remove the last one. 
  - `rm col (<unsigned>)`: remove a column from the table.
     - `(<unsigned>)`: number of the column to be removed. If not set remove the last one. 

##### Notes:
- The unsigned parameter *can not* be greater than the table size!

#####Example commands:
- `rm row 5`: delete row 5.
- `rm col`: delete last column of the table.

***

#### Set/Edit
- `set/edit <string> (<unsigned>) (<unsigned>) <string>`:
  - `set/edit row <unsigned> <string>`: set/edit the content of all the cells in the specified row.
    - `<unsigned>`: number of the row to edit.
    - `<string>`: the new cells content.
  - `set/edit col <unsigned> <string>`: set/edit the content of all the cells in the specified column.
    - `<unsigned>`: number of the column to edit.
    - `<string>`: the new cells content.
  - `set/edit all <string>`: set/edit the content of all the cells in all the table.
    - `<string>`: the new cells content.
  - `set/edit cell <unsigned> <unsigned> <string>`: set/edit the content of a cell
    - `<unsigned>`: number of the row.
    - `<unsigned>`: number of the column.
    - `<string>`: the new cells content.

##### Notes:
- Unsigned parameters *can not* be greater than the table size!
- Set and Edit are aliases, they have the same functions.
- Use `@c@` in the new content of the row/cell to include the old cell content in the new one. 

#####Example commands:
- `set row 1 ciao`: set the content of the first line to "ciao".
- `edit col 24 bazinga`: sets the content of the 24th column to "bazinga".
- `edit cell 4 5 cucu`: sets the content of the cell (4,5) to "cucu".
- `set all <i>@c@</i>`: adds italic tags around all cell contents.
- `edit row 5 <b>@c@</b>`: add bold tags (around the cell content) to every cell in row 5. 

***

#### Join
- `join <string> <unsigned> <unsigned> <string>`:
  - `join rows <unsigned> <unsigned> <string>`: join the content of two rows and then remove the second one.
    - `<unsigned>`: fisrt selected row. The new content will be put in this row.
    - `<unsigned>`: second selected row. After the join, this row will be deleted.
    - `<string>`: the patter for the new row content.
  - `join cols <unsigned> <unsigned> <string>`: join the content of two columns and then remove the second one.
    - `<unsigned>`: fisrt selected column. The new content will be put in this column.
    - `<unsigned>`: second selected column. After the join, this column will be deleted.
    - `<string>`: the patter for the new column content.


**Notes:**
- Unsigned parameters *can not* be greater than the table size!
- In the pattern string you can use `@1@` and `@2@` to refer to the rows/columns contents. `@1@` refer to the content of the first specified item and `@2@` to the second one. 


#####Example commands:
We have two rows (1,5) containing names and we want to create this effect `<2nd row content> is better than <1st row content>`. 

- `join rows 5 1 @1@ is better than @2@`
- `join rows 1 5 @2@ is better than @1@`

***

#### Style
- `style <string> (<unsigned>) <string>`:
  - `style row <unsigned> <string>`: set the `<tr>`(row) tag style.
    - `<unsigned>`: the targeted row position.
    - `<string>`: the new style.
  - `style col <unsigned> <string>`: set the `<th>/<td>` tag style of the selected column (every cell).
    - `<unsigned>`: the targeted column position.
    - `<string>`: the new style.
  - `style cells <unsigned> <string>`: set the `<th>/<td>` tag style of the selected row (every cell).
    - `<unsigned>`: the targeted row position.
    - `<string>`: the new style.
  - `style table <string>`: set the `<table>`(table) tag style.
    - `<string>`: the new style.
  - `style allrows <string>`: set the `<tr>` (row) tag style of every row.
    - `<string>`: the new style.
  - `style allcells <string>`: set the `<th>/<td>` tag style of all the cells in the table.
    - `<string>`: the new style.

##### Notes:
- No control is performed on new style string (so everything can be a style!).
- This application **does not** generate css files. If you specify your own classes as styles they will not be shown in the output file because your css file is not linked into it!

#####Example commands:
- ND

***

#### LineUp
- `lineup`: fill all empty cells and remove elements that exceed from layout column counter.

#####Example commands:
- `lineup`: fill your table null cells and remove exceeding elements.

***

#### WriteRaw
- `WriteRaw`: create a file named: "cleandata.txt" and writes the current raw data. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the raw data will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

#####Example commands:
- `WriteRaw`: write the current table raw data.

***

#### Output
 - `output`: create a file called "output.html" and write the new table with html5 tags. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the output will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

#####Example commands:
- `output`: write the new html table.

***

#### Quit
- `quit`: close the app. *This will not output anything!*

#####Example commands:
- `quit`: close the app.