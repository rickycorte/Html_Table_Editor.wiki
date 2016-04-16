#Available Commands

### Before Reading
This page will list you all the commands with a simple scheme:

- `example <string> <int> (<string>)`: The is the generic command containing all the possible parameter
   - `bazinga <int>`: a specific sub-command
       - `<int>`: the kind of a required parameter
   - `sheldon <int> (<string>)`: another sub-command 
      - `<int>`: the kind of the required parameter
      - `(<string>)`: the kind of an optional parameter

**Note:** the wiki is written step-by-step during development so some commands will not be available immediately because before pushing updates I test them to see if they work fine.

***

### Commands Reference
**Note:** commands are *case-sensitive*! Don't forget this!

#### Test
- `test`: writes a green test message.

***

#### Tprops
- `Tprops`: display table properties such as columns/row numbers.

***

#### Add
- `add <string> (<unsigned>) (<unsigned>)`:
  - `row (<unsigned>)`: add a row in the table (contains cells).
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `erow (<unsigned>) `: add a row in the table (**not** contains cells).
    - `(<unsigned>)`: the position of the new row. If not set it will be added at the end of the table.
  - `col (<unsigned>)`: add a empty column to the table.
     - `(<unsigned>)`: the position of the new column. If not set it will be added at the end of the table.

***

#### Remove
- `rm <string> (<unsigned>)`:
  - `rm row (<unsigned>)`: remove a row from the table.
     - `(<unsigned>)`: number of the row to be removed. If not set remove the last one. 
  - `rm col (<unsigned>)`: remove a column from the table.
     - `(<unsigned>)`: number of the column to be removed. If not set remove the last one. 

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

**Notes:**
- Set and Edit are aliases, they have the same functions.
- Use `@c@` in the new content of the row/cell to include the old cell content in the new one. For example if we want to make a bold row without changing its content we can use `edit row <rowNumber> <b>@c@</b>`.

***

#### WriteRaw
- `WriteRaw`: create a file named: "cleandata.txt" and writes the current raw data. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the raw data will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

***

#### Output
 - `output`: create a file called "output.html" and write the new table with html5 tags. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the output will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

***

#### Quit
- `quit`: close the app. *This will not output anything!*