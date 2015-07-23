Most of the allocation code should work in any version of luatex from 0.60 onwards. (An error is raised if an older luatex is used).

Some of the code to access registers from lua (specifically the `luatexbase.registernumber` function) is implemented using the `newtoken`  library introduced in 0.80. (Note that `newtoken` is a temporary interface documented in the luatex manual as subject to changes before 0.90). 

In luatex releases between 0.60 and 0.70
`luatexbase.registernumber` is implemented by accessing `tex.hashtokens` however this is not totally reliable, not all newly defined tex control sequence names are visible in the hashtokens table in earlier luatex. This should not affect any existing code as the existing `luatexbase` package only provided lua access to attributes and catcode tables via a different interface using lua tables rather than a function. The code for this table interface is enhanced in the `emu-luatexbase` package to work in versions older than 0.80.