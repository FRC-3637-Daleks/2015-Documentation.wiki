**Command Format:**

`name [param1, param2, paramN]`

**Arduino command input:**

`display [String s]` will display the as many characters as will fit on screen (num of columns * num of rows), automagically wrapping text.

`displayRowCol [int row, int column, String s]` will display as many characers will fit on the screen, starting at the listed column and row.

**Arduino command response:**

`error [String s]` returns the name of a failed command.

`button [int n]` returns the number of a pressed button.