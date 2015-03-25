
- *The original "Extensions" page was renamed to "Writing Extensions"*
- *You may also want to look at [Writing Extensions](https://github.com/bmag/emacs-purpose/wiki/Writing-Extensions)*

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc/generate-toc again -->
**Table of Contents**

- [window-purpose-x](#window-purpose-x)
    - [Code1](#code1)
    - [Magit](#magit)
    - [Golden Ratio](#golden-ratio)
    - [Popup Switcher](#popup-switcher)

<!-- markdown-toc end -->

# window-purpose-x
Purpose is bundled with several extensions, which are contained in the `window-purpose-x.el` file.
In order to use them, you need to add this line to your init file:
```elisp
(require 'window-purpose-x)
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

## Magit
Magit extension provides Purpose configurations for [Magit](https://github.com/magit/magit):
- `M-x purpose-x-magit-single-on`: All Magit buffers have the same purpose - `'magit`
- `M-x purpose-x-magit-multi-on`: Each Magit major mode has its own purpose - `'magit-status`, `'magit-diff` and so on
- `M-x purpose-x-magit-off`: Remove Magit configuration

The Magit configurations are pretty straight-forward. Suggestions for improvement are welcome.

## Golden Ratio
Golden Ratio adds some hooks that make [golden-ratio.el](https://github.com/roman/golden-ratio.el) work with Purpose. Activate with `M-x purpose-x-golden-ratio-setup`, deactivate with `M-x purpose-x-golden-ratio-unset`.

## Popup Switcher
Command `M-x purpose-x-psw-switch-buffer-with-purpose` uses [popup-switcher](https://github.com/kostafey/popup-switcher) interface to switch to a buffer with the same purpose as the current buffer.