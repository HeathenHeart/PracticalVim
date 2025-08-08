# Command-line mode

- `:[range]` - selects a specific line or range of lines (e.g: :2,4)
- `:p` - prints the selected line
    - ranges also work with visual mode; if you select a range with visual mode and press `:` the command will apply to that range
- ranges can be specified by pattern using the syntax `:/pattern/,/pattern`
- other ranges to be specified:
    - `1` - first line of file
    - `$` - last line of file
    - `0` - virtual line above the file
    - `.` - line below the cursor
- `:t` copies a line as paste it at the destination
    - `:10t6` copies line 10 and pastes it below line 6
- `:m` moves a line. Similar behavior to :t

example of text with (( 
pattern 
))



