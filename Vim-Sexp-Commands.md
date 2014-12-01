command | description | effect
---|:---|---
`>)` | Slurp at end of form | `...c) d` &#x2192; `...c d)`
`<(` | Slurp at beginning of form | `a (b...` &#x2192; `(a b`
`>(` | Barf at beginning of form | `(a b` &#x2192; `a (b...`
`>(` | Barf at end of form | `(a b` &#x2192; `a (b...`
||
`>f` | Move form one later in list | `(a b) (c d)` &#x2192; `(c d) (a b)`
`<f` | Move form one earlier in list | `(c d) (a b)` &#x2192; `(a b) (c d)`
`>e` | Move element one later in list | `(a b c)` &#x2192; `(b a c)`
`<e` | Move element one earlier in list | `(b a c)` &#x2192; `(a b c)`
||
`<I`| Insert at beginning of form |
`>I`| Insert at end of form |
||
`dsf` | Splice current form into parent | `(b [a] c)` &#x2192; `(b a c)`