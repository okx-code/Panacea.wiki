| Token | Spec | Function |
|-------|------|----------|
| `p` | `num ->` | Print as ASCII character without newline |
| `p` | `str ->` | Print string without newline |
| `p` | `any ->` | Inspect and print |
| `P` | `num ->` | Print number without newline |
| `P` | `str ->` | Print string with newline |
| `P` | `list -> list` | Pop; remove the first element |
| `o` | `num -> str` | Convert to ASCII character |
| `D` | `any -> any, any` | Duplicate.
| `d` | `any, int -> list[any]` | Duplicate `int` times into a list. `0, 3` -> `[0, 0, 0]`
| `C` | `num -> int` | Ceiling; round up.
| `C` | `list[any], int -> list[list]` | Chunk every: Split into chunks of length `int`. The last chunk may be shorter than `int`.
| `c` | `num -> int` | Floor; round down.
| `c` | `list[any], int -> list[list]` | Chunk every (discard): Split into chunks of length `int`. If the last chunk does not have enough elements, it will be discarded.
| `>` | `num -> num` | Increment.
| `>` | `str -> str` | Extend; append the last character.
| `<` | `num -> num` | Decrement.
| `<` | `str -> str` | Dextend; remove the last character.
| `R` | `num -> list[num]` | 1-indexed range: `1..num`
| `r` | `num -> list[num]` | 0-indexed range: `0..num`
| `R` | `str -> list[str]` | Prefixes; `ab` -> `[ab, a]`
| `r` | `str -> list[str]` | Characters; `ab` -> `[a, b]`
| `r` | `list[any] -> list[any]` | Reverse.
| `g` | `-> bool` | Random; `true` or `false`, with 50% chance for each
| `e` | `list[any] -> fun(any -> any) -> list[any]` | Map; call the function on the next line with each element in the list |
| `a` | `list[any] -> fun(any -> bool) -> bool` | Any; call the function on the next line with each element in the list. If any return true, `true`. Otherwise, `false`.
| `f` | `list[any] -> fun(any -> bool) -> list[any]` | Filter; keep elements on which the function returns true.
| `n` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 0-indexed.
| `N` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 1-indexed.
| `s` | `list[num] -> num` | Sum.
| `s` | `int -> int` | Sum of digits.
| `!` | `any -> bool` | True if `any` is `false` or `nil`, false otherwise.
| `?` | `any -> bool` | Coerce to boolean; False if `any` is `false` or `nil`, true otherwise. Equal to `!!`.
| `=` | `any, any -> bool` | Equal? `==`
| `:` | `any, any -> bool` | Exactly equal? `===`
| `q` | `num -> num` | Square root or sqrt
| `+` | `num, num -> num` | Add.
| `+` | `str, any -> str` | Concatenate.
| `+` | `list, list -> list` | Concatenate.
| `-` | `num, num -> num` | Subtract.
| `-` | `list, list -> list` | List subtraction.
| `*` | `num, num -> num` | Multiply.
| `*` | `list, list -> list` | Vectorized multiplication.
| `^` | `num, num -> num` | Exponent.
| `^` | `list, list -> list` | Vectorized exponentiation.
| `/` | `num, num -> num` | Divide.
| `/` | `list, list -> list` | Vectorized division.
| `{` | `num -> bool` | Is even?
| `}` | `num -> bool` | Is odd?
| `j` | `num, num -> num` | Join digits (multiplies the second argument by ten, adds the first).
| `i` | `str -> int` | Convert to integer.
| `i` | `int -> str` | Convert to string.
| `I` | `str -> flt` | Convert to float.
| `I` | `list -> int` | Length.
| `I` | `int -> int` | Length.
| `_` | `-> any` | Peek next input.
| `[` | `-> any` | First input.
| `]` | `-> any` | Second input.
| `E` | `str -> any` | Evaluate as Elixir code.
| ` ` | | Separator.