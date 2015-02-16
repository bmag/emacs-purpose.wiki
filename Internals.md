# Purpose detection
For Purpose to work, it needs to determine the purpose of buffers and windows. The following functions are of interest:
- `purpose-window-purpose`: return a window's purpose
- `purpose-buffer-purpose`: return a buffer's purpose
- `purpose-windows-with-purpose`: return a list of windows that have a certain purpose
- `purpose-buffers-with-purpose`: return a list of buffers that have a certain purpose

## Determining a window's purpose
Determining a window's purpose is easy - it's always the same as the purpose of the buffer displayed in it.  
If a window's buffer was changed from a buffer with purpose `'foo` to a buffer with purpose `'bar`, then the window's purpose also changed from `'foo` to `'bar`.

## Determining a buffer's purpose
Determining a buffer's purpose is more tricky, and is decided by the buffer's name and by its major mode. There are several checks, and the first check that finds a proper purpose - that's the buffer's purpose.  
These are the checks:

1. Is it a dummy buffer?  
If the buffer's name starts with "\*pu-dummy-" and ends with "\*", then its a dummy buffer. For example, a buffer named `*pu-dummy-edit*` has the purpose `'edit`

2. Is the buffer's exact name matched to a purpose?  
The variable `purpose-name-purposes` holds a mapping of names to purposes. If the buffer's name matches exactly one of the names in `purpose-name-purposes`, return the name's purpose.  
For example, if `purpose-name-purposes` maps "\*shell\*" to purpose `'terminal`, then a buffer named `*shell*` has the purpose `'terminal`.

3. Does the buffer's name match a regular expression?  
The variable `purpose-name-regexp-purposes` holds a mapping of regexps to purposes. If the buffer's name matches a regexp in `purpose-name-regexp-purposes`, return the regexp's purpose.  
For example, if `purpose-name-regexp-purposes` maps ".py$" to purpose `'python`, then a buffer named `foo.py` has the purpose `'python`.  
If a name matches more than one regexp, then the purpose of one of those regexps will be returned, by which one is not defined.

4. Is the buffer's major mode matched to a purpose?  
The variable `purpose-mode-purposes` holds a mapping of major modes to purposes. If the buffer's mode is one of the modes in `purpose-mode-purposes`, or is derived from one them, return that mode's purpose. If a mode matches more than one entry in `purpose-mode-purposes`, then the purpose of the most direct mode is used.  
For example, if `purpose-mode-purposes` maps `'prog-mode` to purpose `'edit`, and maps `'python-mode` to purpose `'python`, then a buffer with major mode `'emacs-lisp-mode` has the purpose `'edit`, but a buffer with major mode `'python-mode` has the purpose `'python`.

5. If the buffer doesn't match any of the above, return the default purpose `'general`.

# Display and window choice

## Window dedication (purpose, buffer)
A window can be dedicated to its buffer or to its purpose. A window that is dedicated to its buffer will not be used for displaying other buffers. A window that is dedicated to its purpose can be used for displaying other buffers, but only if they have the same purpose as the window's current buffer.  
The relevant functions are:
- `window-dedicated-p`, `set-window-dedicated-p`: get/set the window's buffer-dedication state
- `purpose-window-purpose-dedicated-p`, `purpose-set-window-purpose-dedicated-p`: get/set the window's purpose-dedication state

\<TODO\>:
- display functions (level 1)
- `purpose--action-function`, `purpose-select-buffer` (level 2)
- `purpose-switch-buffer`, `purpose-pop-buffer`, etc. (level 3)

# Overrides and advices
\<TODO\>