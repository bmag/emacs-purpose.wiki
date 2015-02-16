# Open files and switch buffers
Key | Command | What it does
--- | ------- | ------------
`C-x b` | `ido-switch-buffer` | Switch to a buffer, show it in a window determined by Purpose
`C-u C-x b` | `switch-buffer-without-purpose` | Switch to a buffer without considering Purpose
`C-u C-u C-x b` | `purpose-switch-buffer-with-purpose` | Like `C-x b`, but limit the buffer choice to buffers with the same purpose as the current buffer
`C-x C-f` | `ido-find-file` | Open a file, show it in a window determined by Purpose
`C-u C-x C-f` | `find-file-without-purpose` | Open a file without considering Purpose
- Replace `C-x` with `C-x 4` in any of the above to show the buffer in another window.
- Replace `C-x` with `C-x 5` in any of the above to show the buffer in another frame.

