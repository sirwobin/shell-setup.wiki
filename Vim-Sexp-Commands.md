command | description | effect
---|:---|---
`>)` | Slurp at end of form | `...c) d` &#x2192; `...c d)`
`<(` | Slurp at beginning of form | `a (b...` &#x2192; `(a b`
`>(` | Barf at beginning of form | `(a b` &#x2192; `a (b...`
`>(` | Barf at end of form | `(a b` &#x2192; `a (b...`