# File management

- `:ls` - opens the current list of buffers
- `:bnext` - moves to the next buffer
- `:bprev` - has an obvious meaning as well
- `:bfirst` - moves to the first buffer
- `:blast` - moves to the next buffer
- `<C-^>` - alternates to the next buffer: note that this is `<C-Shift-6>`
- `:bdelete` - deletes a buffer. Note that the file itself is not deleted.

## Windows

- `<C-w>v` - creates a new window vertically (more useful)
- `<C-w>s` - creates a new window horizontally
- `:vsp` {file} - splits the window vertically with the file specified.
- `:sp` {file} - splits the window horizontally with the file specified
- `<C-w>hjkl` - navigates the open windows
- `<C-w>w` - toggles open windows
- `<C-w>c` - closes the window
- `<C-w>o` - closes all other windows, leaves current one open.

## Tabs

- `:tabe` - creates a new tab
- `<C-w>T` - creates a new tab using the current window
- `gt` - toggles the next tab
- `gT` - toggles previous tab

## Files management

- `:e[dit] {file}` - opens a file
- `:find {file} - finds a file in the path.

## file explorer

- `:Explore`, or `:E` - opens the file explorer (netrw
