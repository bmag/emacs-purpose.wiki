The "purpose configuration" is a collection of variables that define the purpose of each buffer. The configuration is split into 3 layers: user settings, extensions settings, and default settings. Furthermore, each layer of settings is built from 3 mappings: mode-purposes, name-purposes and regexp-purposes. On top of that, each layer has 2 sets of variables: compiled and interface (non-compiled).

## User Settings
The user settings are intended for use by Emacs users (duh!). These settings take precedence over extensions settings and default settings.

Interface variables:  
- `purpose-user-mode-purposes`: a mapping of modes to purposes. This is an alist that satisfies `purpose-mode-alist-p`. This is a custom variable and can be changed through the `customize` interface. When setting this variable from elisp code, you should call `purpose-compile-user-configuration` for the changes to take effect.  
- `purpose-user-name-purposes`: a mapping of names to purposes. This is an alist that satisfies `purpose-name-alist-p`. This is a custom variable and can be changed through the `customize` interface. When setting this variable from elisp code, you should call `purpose-compile-user-configuration` for the changes to take effect.  
- `purpose-user-regexp-purposes`: a mapping of regexps to purposes. This is an alist that satisfies `purpose-regexp-alist-p`. This is a custom variable and can be changed through the `customize` interface. When setting this variable from elisp code, you should call `purpose-compile-user-configuration` for the changes to take effect.  

Compiled variables:  
- `purpose--user-mode-purposes`: this variable is compiled according to `purposer-user-mode-purposes` when `purpose-compile-user-configuration` is called, or when `purpose-user-mode-purposes` is changed through the `customize` interface. This is a hash-table of mode-purpose pairs.  
- `purpose--user-name-purposes`: this variable is compiled according to `purposer-user-name-purposes` when `purpose-compile-user-configuration` is called, or when `purpose-user-name-purposes` is changed through the `customize` interface. This is a hash-table of name-purpose pairs.  
- `purpose--user-regexp-purposes`: this variable is compiled according to `purposer-user-regexp-purposes` when `purpose-compile-user-configuration` is called, or when `purpose-user-regexp-purposes` is changed through the `customize` interface. This is a hash-table of regexp-purpose pairs.  

## Extensions Settings
\<TODO\>

## Default Settings
These are the default settings, which have a lower priority than the user settings and extensions settings. The default settings are hard-coded, and are not meant to be changed (though you could if you try hard). The exact default configuration is listed in the function `purpose-compile-default-configuration`.

- `purpose--default-mode-purposes`: a hash-table of mode-purpose pairs.  
- `purpose--default-name-purposes`: a hash-table of name-purpose pairs.  
- `purpose--default-regexp-purposes`: a hash-table of regexp-purpose pairs.  
- `purpose-compile-default-configuration`: this function generates the contents of `purpose--default-mode-purposes`, `purpose--default-name-purposes` and `purpose--default-regexp-purposes`.  
- `purpose-use-default-configuration`: toggles whether the default settings sould be considered when getting a buffer's purpose. When this is `nil`, the default settings are ignored. When this is non-nil, the default settings are used for cases where the user settings and the extensions settings don't produce a purpose. This is a custom variable and can be changed through the `customize` interface.

---
- \<TODO\>: `purpose-mode-alist-p`, `purpose-mode-alist-entry-p`, etc.