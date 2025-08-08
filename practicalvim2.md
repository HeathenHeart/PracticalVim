# Practical VIM

## Basic commands

- `h`, `j`, `k`, `l` for general movement
- `u` - undo the last change (concept of change is when you get out of insert mode for example)
- `_` goes to the start of the line
- `$` goes to the end of the line
- `w` moves to the start of the next word
- `b` moves to the start of the previous word
- `e` moves to the end of the next word

## Moving into insert mode

- `i` enters insert mode before the cursor
- `I` enters insert mode at the start of the line
- `a` enters insert mode after the cursor
- `A` enters insert mode at the end of the line

## Operators

- `d` - Delete
- `c` - Change - deletes and turn into insert mode
- `y` - yank - AKA copy
- `p` - pastes after the cursor
- `P` - pastes before the cursor
- `gu` - lowercase
- `gU` - uppercase
- `g~` - swap case
- `>` - indent right
- `<` - indent left
- `=` - Auto-indent

Almost all operators can be used with all motions

## Motions

- `h`, `j`, `k`, `l` are general motions
- `_` - start of the line (takes indent into account)
- `^` - first non-blank character of the line
- `0` - start of the line (absolute)
- `g` at the start of the previous motions change the behavior to display lines
    - `gj` and `gk` moves display lines.
    - `g0` goes to the first character of the display line
    - `g$` goes to the end of the display line
- `%` - to the next matching delimiter
- `w` - start of next word
- `b` - start of previous word
- `e` - end of next word
- `ge` - end of previous word
- Capitalizing `W`, `B`, `E`, and `gE` moves by WORD instead.
- `/` can also be used as a motion
    - `d/word` deletes to the word
- `<C-d>` moves the cursor half a page down
- `<C-u>` moves the cursor half a page up

## Text objects
- `a` and `i` are used as "motions", for "around delimiter" and "inside delimiter". Delimiter can be:
    - `(` - parenthesis
    - `{` - braces
    - `[` - brackets
    - `<` - angle brackets
    - `'` - single quotes
    - `"` - double quotes
    - `\`` - back ticks
    - `t` - a tag in the form of <xml>text</xml>
- Text objects can also be chunks of text such as words, sentences and paragraphs.
    - `w` - for a single word
    - `W` - for a WORD
    - `s` - sentence (between two dots)
    - `p` - paragraph


## Deletion

- `d` is the command for general deletion, with multiple usages. Must be used with a motion.
    - `dl` deletes a character (basically useless as it can be replaced with `x`)
    - `dd` deletes a full line
    - `dw` deletes to the end of the word
    - `d^` deletes to the beginning of the line. Note that `d_` doesn't, which is counter-intuitive
    - `d$` deletes to the end of the line
    - `di` is for delete inside. Most common usages are:
    - `diw` which deletes inside a word
    - `di(` deletes everything inside parenthesis
    - `di"` deletes everything inside double quotes
    - `da` is for delete around. Similar to `di` but it includes the character. So, `daw` deletes a full word
        including whitespace. `da(` deletes everything inside parenthesis including the parenthesis.
    - `df` is for delete until a specific character. So, `dfc` would delete until the next c, and include c
    - `dt` has similar functionality but doesn't include the character itself

- `c` is "change", and also works for deletion, but enters insert mode. All motions for `d` are also valid, but
    entering insert mode. So, `ciw` would be equivalent of `diwi`
- `C` changes from the cursor to the end of the line
- `x` deletes a single character
- `s` deletes a single character and enters insert mode
- `S` deletes the whole line and enters insert mode

## Find characters

- `f` finds a character **in the same line**, after the position of the cursor and puts the cursor on top of it
- `F` find a character **in the same line** but before the cursor.
- `t` and `T` have the same functionality, but puts the cursor immediately before
    - `;` repeats the same find command (finds next character)
    - `,` repeats the find command backwards
- `/word` searches for a word in the whole document
    - `n` repeats the search forward
    - `N` repeats the search backward
    

