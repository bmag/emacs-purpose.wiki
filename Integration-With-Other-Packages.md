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

[Popwin](https://github.com/m2ym/popwin-el) replicates the window layout when it creates the popup window, but doesn't restore the purpose-dedication state of the windows. Also, Purpose advises `popwin:replicate-window-config` so Purpose is inactive while the function runs.  
Until the PR is merged into Popwin, you can use [this fork](https://github.com/bmag/popwin-el) which works well with Purpose.

# guide-key

- **status: Pending approval of [pull request](https://github.com/m2ym/popwin-el/pull/121) (see [Popwin](#popwin))**

[guide-key](https://github.com/kai2nenobu/guide-key) uses Popwin. Once Popwin works well with Purpose (see [Popwin](#popwin)), guide-key will work well too.