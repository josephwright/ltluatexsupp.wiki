## Prefixed names

The current latex format code initialises most luatex primitives with a `luatex` prefix, so `\luatexattribute` rather than `\attribute` etc. This differs from the command names in the luatex manual and can lead to some awkward names such as `\luatexluafunction`. It is however reflected in the names used by some existing package defined macro names such as `\newluatexattribute` rather than `\newattribute`.

This package currently proposes that the primitives are initialised without prefix, and it models the macro names that it defines on that style.  Note that while testing over the 2015/01/01 format, _both_ sets of primitive names are defined. It may be that that is needed long term, or perhaps the prefixed names (or most of the prefixed names) can be deprecated/removed.


## luatexbase tex code

Currently the `luatexbase` emulation is in a file of a different name (`emu-luatexbase.sty`).

It could be renamed to `luatexbase.sty` but if packages are directly referencing component parts for example `\RequirePackage{luatexbase-attr}` either these need to be suppressed with essentially empty package files, or (as in the current `emu-luatexbase`) the relevant internal command names need to be defined to suppress loading, however that can be tricky if the central code has not been loaded, unless those `ver@...` commands were defined in the format, so in practice empty package files may be needed if the desire is no change of existing documents or packages loading luatexbase is needed.

As the module system is not copied in full, currently `\RequireModule` is defined as a simple wrapper around
require() in `emu-luatexbase`.

As noted above ltluatex drops `luatex` from command names, this is most noticeable for `\newattribute` where currently there is balance with `\newattribute` giving a `luatex.sty` defined version and `\newluatexattribute` giving a `luatexbase` defined version. Here `ltluatex` only defines `\newattribute` with a new definition that is completely different internally (relying  on the registernumber() function) but also defining a  luatexbase.attributes (meta)table as before. Testing with packages suggests that making this available under both names (`\let` to the same definition) is likely to be needed.



#### etex.sty

Not specifically related to luatex but as the new code is based on the latex 2015 `\e@alloc` allocation and does not load `etex.sty` when used with latex, etex package commands such as `\reserveinserts` or `loccount` are not defined by default.

In LaTeX prior to the 2015 release, the luatexbase emulation forces the loading of the `etex.sty` package and then patches it to match luatex, as for the plain tex usage with `etex.src`. 

In plain based formats the code is based on `etex.src` for all classic register types so compatibility with existing code should be good. As in the existing code, the `etex.src` macros are patched for extended luatex range. Probably `etex.src` should be updated not to require that but that can be deferred, in addition to the patches made by the `luatex`/`luatexbase` code, the range of `\newfam` is increased from 16 to 256 (to match the range used in the latex 2015 allocation mechanism in xetex and luatex).



## luatexbase lua code

#### module declaration
The `luatexbase` version of `luatexbase.provides_module` returns four print functions with an idiom

```
local err, warning, info, log = luatexbase.provides_module({name=...})
```

This is syntactically correct with the `ltluatex` code but `err`, `warning`, `info` and `log` are defined to be nil by lua function calling rules. The `emu-luatexbase` wraps the `ltuatex` definition in a function supporting the older interface, although currently `ltluatex` only provides three message types, so `info` and `log` will both be the same function, defined using `module_log`.

The package specific error printing is available in the base `ltluatex` interface via the functions  `luatexbase.module_error`,  `luatexbase.module_warning` or  `luatexbase.module_log`.
For example:
```
luatexbase.module_warning("mypackage", "the warning message")
```


#### Catcode tables

Currently basic catcodetable allocation is in ltluatex core but catcodetable stack handling is in a subsidiary package. Probably the interface should be arranged that if you load `luatexbase` by name you get both. More testing is required on how compatible this layer is with existing code. In particular probably a metatable matching the one used for attributes will be needed. Also the names of the existing pre-defined tables are currently different. `emu-luatexbase` just defines on of the old names, so that `fontspec` works but probably a better compatibility will be required here.

#### Callback control.

Mostly the callback handling should be fully compatible apart from some differences around `luatexbase.reset_callback`. This is not provided in the base `ltuatex` code, equivalent functionality is provided by a combination of `remove_from_callback_ and `disable_callback`.

 However  `luatexbase.module_error` is provided in `emu-luatexbase` package.

Similarly `priority_in_callback` is only defined in `emu-luatexbase`. For most uses this function was just used as a boolean test (eg its use in `polyglossia-frpt.lua`) for which `ltluatex` provides the function `in_callback` returning a boolean. `emu-luatexbase` provides  `priority_in_callback`  and also makes `in_callback` available as `is_active_callback` to match the name in the (unreleased?) version 0.7 of `luatexbase`.


The priority optional fourth argument of `add_to_callback` is legal but ignored in `ltuatex` due to general lua calling conventions. If control over the order of functions in a callback list is required then the extended version of `remove_from_callback` provided by `ltuatexbase may be used to re-order the list in any way required. See the file `test2.tex` where a list is re-ordered.

When defining a user defined callback, the callback type defined as `first` in `luatexbase` is called `exclusive` in `ltluatex`. Currently `emu-luatexbase` does not provide the old name, if this is required it may be better (and certainly simpler) to just provide the alias directly in the core code.


## luatex.sty code

As for `luatexbase` the main issue is to prevent the older code loading if ltluatex is previously loaded (or included in the format). As `luatexbase` copies the  `luatex` package for much of its allocation and catcodetable setup most of the comments above apply equally to `luatex`. One extra feature here is that `luatex.sty` defines its version of `\newattribute` with `\newcommand` so you get an error on that name clash even if the package is only loaded. `emu-luatexbase` currently defines `ver@luatex.sty` to suppress loading along with suppressing `luatexbase`. This allows documents explicitly loading `\usepackage{luatex}` to continue to function, although more testing of exact level of compatibility needs to be done.


## luaotfload and fontspec
As far as we can tell the current layer of compatibility with `luatexbase` allows both these packages to be used unchanged.

