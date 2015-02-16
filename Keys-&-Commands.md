Key | Command | What it does
--- | ------- | ------------
`C-x b` | `ido-switch-buffer` | Switch to a buffer, show it in a window determined by its Purpose
`C-u C-x b` | `switch-buffer-without-purpose` | Switch to a buffer without considering Purpose
`C-u C-u C-x b` | `purpose-switch-buffer-with-purpose` | Like `C-x b`, but limit the buffer choice to buffers with the same purpose as the current buffer
- Replace `C-x` with `C-x 4` in any of the above to show the buffer in another window.
- Replace `C-x` with `C-x 5` in any of the above to show the buffer in another frame.

