- The original "Extensions" page was renamed to "Writing Extensions"
- You may also want to look at [Writing Extensions](https://github.com/bmag/emacs-purpose/wiki/Writing-Extensions)

Purpose is bundled with several extensions, which are contained in the `purpose-x.el` file.
In order to use them, you need to add this line to your init file:
```elisp
(require 'purpose-x)
```
Below is a list of those extensions. Note that some of these extensions have a prototype quality, and are there mostly do demonstrate what you can do with Purpose.

## Code1
Code1 provides a window layout for writing code. It's quite simple and has a prototype nature, and works best with Emacs 24.4 and newer.
Set it up with `M-x purpose-x-code1-setup`:

![Code1](https://github.com/bmag/emacs-purpose/blob/master/images/code1.png)

- **Main window:** code
- **Top left:** directory of current file. Uses Dired with `dired-hide-details-mode`. Updated only when Purpose selects a buffer (this could be improved)
- **Bottom left:** currently opened files. Uses IBuffer with `ibuffer-auto-mode` and a custom filter.
- **Right:** list of Imenu entries of current file. Uses imenu-list.

To close Code1, use `M-x purpose-x-code1-unset` - this cleans everything relevant, but doesn't change the layout.

