#Available Commands

**Note:** commands are *case-sensitive*! Don't forget this!

- `test`: writes a green test message.

- `add <string> (<unsigned>) (<unsigned>)`:
  - `row (<unsigned>)`: add a row at a dired position. If no position is specified it will be added at the end.

- `WriteRawData`: create a file named: "cleandata.txt" and writes the current raw data. **Note:** If the file is not empty, *the content will be replaced*; If you edit the table with other commands *the raw data will be changed accordingly to your "requests"*, keep this in mind if you don't want unespected outputs!

- `quit`: clore the app. *This will not output anything!*