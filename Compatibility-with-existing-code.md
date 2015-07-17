## Prefixed names

The current latex format code initialises most luatex primitives with a `luatex` prefix, so `\luatexattribute` rather than `\attribute` etc. This differs from the command names in the luatex manual and can lead to some awkward names such as `\luatexluafunction`. It is however reflected in the names used by some existing package defined macro names such as `\newluatexattribute` rather than `\newattribute`.

This package currently proposes that the primitives are initialised without prefix, and it models the macro names that it defines on that style.  Note that while testing over the 2015/01/01 format, _both_ sets of primitive names are defined. It may be that that is needed long term, or perhaps the prefixed names (or most of the prefixed names) can be deprecated/removed.


## luatexbase tex code

Currently the `luatexbase` emulation is in a file of a different name (`emu-luatexbase.sty`).

It could be renamed to `luatexbase.sty` but if packages are directly referencing component parts for example `\RequirePackage{luatexbase-attr}` either these need to be suppressed with essentially empty package files, or (as in the current `emu-luatexbase`) the relevant internal command names need to be defined to suppress loading, however that can be tricky if the central code has not been loaded, unless those `ver@...` commands were defined in the format, so in practice empty package files may be needed if the desire is no change of existing documents or packages loading luatexbase is needed.

As the module system is not copied in full, currently `\RequireModule` is defined as a simple wrapper around
require() in `emu-luatexbase`.

As noted above ltluatex drops `luatex` from command names, this is most noticeable for `\newattribute` where currently there is balance with `\newattribute` giving a `luatex.sty` defined version and `\newluatexattribute` giving a `luatexbase` defined version. Here `ltluatex` only defines `\newattribute` with a new definition that is complete;y different internally (relying  on the registernumber() function) but operational like the luatexbase one, with the allocation visible in the luatexbase.attributes (meta)table. Testing with packages suggests that making this available under both names (`\let` to the same definition) is likely to be needed.



#### etex.sty

Not specifically related to luatex but as the new code is based on the latex 2015 `\e@alloc` allocation and does not load `etex.sty` when used with latex, etex package commands such as `\reserveinserts` or `loccount` are not defined by default.

Currently the code has no provision for LaTeX prior to the 2015 release. Alternatives would be to make it `\RequirePackage[2015/01/01]{latexrelease}` in that case to update itself, or to force it to take the `plain` code path and input `etex.src` or to input `etex.sty` or to just define `\e@alloc` and enough to allow the latex code path to be taken. To be decided ...

In plain based formats the code is based on `etex.src` for all classic register types so compatibility with existing code should be good. As in the existing code, the `etex.src` macros are patched for extended luatex range. Probably `etex.src` should be updated not to require that but that can be deferred, in addition to the patches made by the `luatex`/`luatexbase` code, the range of `\newfam` is increased from 16 to 256 (to match the range used in the latex 2015 allocation mechanism in xetex and luatex).



## luatexbase lua code

#### module declaration
The `luatexbase` version of `luatexbase.provides_module` returns four print functions with an idiom

```
local err, warning, info, log = luatexbase.provides_module({name=...})
```

This is syntactically correct with the `ltluatex` code but `err`, `warning`, `info` and `log` are defined to be nil so that any use of

```
warning("zzzz")
```
would be a syntax error.

Currently it seems that most packages (other than `luatexbase` itself) either do not define the print functions this way or do not use them and so the current code seems compatible in practice, but this could be reviewed.

The package specific error printing is available in `ltluatex` via a syntax such as
```
module_error("mypackage", "the warning message")
```
Thus if the core keeps the current definition a compatibility layer could define a version that returned functions making calls to `module_error` etc, if needed. (Need to check `gregorio` package use here.)

#### Catcode tables

Currently basic catcodetable allocation is in ltluatex core but catcodetable stack handling is in a subsidiary package. Probably the interface should be arranged that if you load `luatexbase` by name you get both. More testing is required on how compatible this layer is with existing code. In particular probably a metatable matching the one used for attributes will be needed. Also the names of the existing pre-defined tables are currently different. `emu-luatexbase` just defines on of the old names, so that `fontspec` works but probably a better compatibility will be required here.

#### callback control.

Mostly the callback handling should be fully compatible apart from some differences around `luatexbase.reset_callback`. There are very few uses of this, perhaps some package adjustment may be required or the current emulation in `emu-luatexbase` could be improved.

Similarly `priority_in_callback` is not supported returning a number although `emu-luatexbase` emulates this with the new `luatexbase.added_to_callback` returning a boolean which is enough for many uses eg its use in `polyglossia-frpt.lua`


## luatex.sty code

As for `luatexbase` the main issue is to prevent the older code loading if ltluatex is previously loaded (or included in the format). As `luatexbase` copies the  `luatex` package for much of its allocation and catcodetable setup most of the comments above apply equally to `luatex`. One extra feature here is that `luatex.sty` defines its version of `\newattribute` with `\newcommand` so you get an error on that name clash even if the package is only loaded. `emu-luatexbase` currently defines `ver@luatex.sty` to suppress loading along with suppressing `luatexbase`. This allows documents explicitly loading `\usepackage{luatex}` to continue to function, although more testing of exact level of compatibility needs to be done.


## luaotfload and fontspec
As far as we can tell the current layer of compatibility with `luatexbase` allows both these packages to be used unchanged.

