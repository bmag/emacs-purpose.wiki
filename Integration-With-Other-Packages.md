Some packages need special attention when working with Purpose. This
page lists issues and solutions for making Purpose and those packages
work well together.  
If you discover a package that doesn't work well with Purpose, you
are encouraged to report it. If you also manage to solve the issue,
you are encouraged to submit the solution as well.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc/generate-toc again -->
**Table of Contents**

- [Helm](#helm)
- [Hydra](#hydra)
- [Magit](#magit)
- [Neotree](#neotree)
- [Popwin](#popwin)
- [guide-key](#guide-key)

<!-- markdown-toc end -->

# Helm

- **status: Basic Helm usage works OK with Purpose. No user config
  needed. Improvement is desirable.**

[Helm](https://github.com/emacs-helm/helm) uses a popup window for showing candidates. To avoid interfering
with how Helm opens that window, Purpose ignores buffers whose names
start with "\\*helm" or "\\*Helm". This works well for the basic popup
window. However, opening a help buffer while inside a helm session seems
to display the help buffer in a wrong window. A full integration of
Purpose and Helm requires good knowledge of both packages, and should
happen in the future.

# Hydra

- **status: Purpose and Hydra work well together. No user config needed.**

[Hydra](https://github.com/abo-abo/hydra) uses a special \*LV\* window for showing available keys, when a
Hydra has been invoked. To avoid window-managing conflicts between Hydra
and Purpose, Purpose doesn't try to control the display of the \*LV\*
buffer. This fix works well and is activated automatically by Purpose.

# Magit

- **status: Purpose and Magit work well together. Minor user config
  needed.**

Purpose includes an extension that gives purposes to [Magit](https://github.com/magit/magit) buffers, thus
allowing Purpose and Magit to work together well. To activate the
extension, you can either:
```elisp
(require 'window-purpose-x)
(purpose-x-magit-single-on)
```
Or:
```elisp
(require 'window-purpose-x)
(purpose-x-magit-multi-on)
```
For more, see [Extensions](https://github.com/bmag/emacs-purpose/wiki/Extensions#magit)

# Neotree

- **status: Purpose and Neotree work well together. No user config needed.**

Purpose overrides [Neotree](https://github.com/jaypei/emacs-neotree)'s `neo-global--create-tree` with an advice, adds a configuration for Neotree and defines an entry for Neotree in `purpose-special-action-sequences`. Also, Purpose sometime overrides how a file is opened from the Neotree window. If the user opens a file with `RET`, then Purpose is used. Otherwise, if the user opens with `|`, `-` or `<prefix argument> RET`, original Neotree behavior is used. This fix works well and is activated automatically by Purpose.

# Popwin

- **status: Pending approval of [pull request](https://github.com/m2ym/popwin-el/pull/121)**
- **status: partially working with Purpose**

Using Purpose and [Popwin](https://github.com/m2ym/popwin-el) together is a bit problematic, and has two aspects.

First, Popwin replicates the window layout when it creates the popup window, but doesn't restore the purpose-dedication state of the windows. Also, Purpose advises `popwin:replicate-window-config` so Purpose is inactive while the function runs.  
Until the PR is merged into Popwin, you can use [this fork](https://github.com/bmag/popwin-el) which works well with Purpose.

Second, both Purpose and Popwin change how `display-buffer` works. Purpose does it by setting the variable `display-buffer-overriding-action`, while Popwin sets `display-buffer-alist`. The result is that Popwin is not called for any buffer that is handled by Purpose. In this case, Popwin will only work for buffers that match `purpose-action-function-ignore-buffer-names` and for buffers that Purpose isn't able to display.  
If you want to use Purpose and still get a popup behavior for certain buffers, you have two options:  
- 1. add entries to `purpose-action-function-ignore-buffer-names` for the buffers that you want to popup.  
- 2. use extension [`purpose-x-popwin-setup`](https://github.com/bmag/emacs-purpose/wiki/Extensions#popup-buffers-popwin-emulation) instead of Popwin, which gives buffers a popup behavior without using Popwin itself.

# guide-key

- **status: Pending approval of [pull request](https://github.com/m2ym/popwin-el/pull/121) (see [Popwin](#popwin))**

[guide-key](https://github.com/kai2nenobu/guide-key) works well with Purpose, except for one issue. When guide-key's window is created, it removes the purpose-dedicated state of all windows except for the currently selected one. The reason for this is that guide-key uses the function `popwin:popup-buffer` from Popwin. Once this issue if fixed (see [Popwin](#popwin)), guide-key and Purpose will work together without any problems.