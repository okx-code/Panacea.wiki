| Token | Spec | Function |
|-------|------|----------|
| `p` | `num ->` | Print as ASCII character without newline |
| `p` | `str ->` | Print string without newline |
| `p` | `any ->` | Inspect and print |
| `P` | `num ->` | Print number without newline |
| `P` | `str ->` | Print string with newline |
| `P` | `list -> list` | Pop; remove the first element |
| `o` | `num -> str` | Convert to ASCII character |
| `o` | `list[any] -> list[any]` | Unique. |
| `v` | `num -> list[num]` | Proper divisors. |
| `v` | `str -> str` | Capitalize; uppercase the first character and lowercase everything else.
| `v` | `list[str] -> str` | Join with empty string. |
| `V` | `num -> list[num]` | Divisors. |
| `V` | `str -> list[str]` | Split on whitespace. |
| `V` | `list[str] -> str` | Join with spaces.
| `D` | `any -> any, any` | Duplicate.
| `G` | `any, any -> any, any` | Swap top two elements in stack.
| `C` | `num -> int` | Ceiling; round up.
| `C` | `list[any], int -> list[list]` | Chunk every: Split into chunks of length `int`. The last chunk may be shorter than `int`.
| `C` | `str -> str` | Uppercase.
| `c` | `num -> int` | Floor; round down.
| `c` | `list[any], int -> list[list]` | Chunk every (discard): Split into chunks of length `int`. If the last chunk does not have enough elements, it will be discarded.
| `c` | `str -> str` | Lowercase.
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
| `u` | `any -> any, any, any` | Run and swap with input; Run the function on the next line and push that to the stack with the first input and the initial value. |
| `w` | `any -> fun(any -> any) -> any` | Run the function on the next line with the top of the stack until the value does not change.
| `n` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 0-indexed.
| `N` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 1-indexed.
| `s` | `list[num] -> num` | Sum.
| `s` | `int -> int` | Sum of digits.
| `s` | `str -> str` | Reverse.
| `d` | `list[num] -> num` | Product.
| `d` | `num ->  num` | Product of digits.
| `d` | `str -> str` | Last character.
| `!` | `any -> bool` | True if `any` is `false` or `nil`, false otherwise.
| `?` | `any -> bool` | Coerce to boolean; False if `any` is `false` or `nil`, true otherwise. Equal to `!!`.
| `=` | `any, any -> bool` | Equal? `==`
| `:` | `any, any -> bool` | Exactly equal? `===`
| `;` | `any, any -> bool` | Boolean and.
| `q` | `num -> num` | Square root or sqrt
| `q` | `list[any] -> any` | Head; get the first element.
| `+` | `num, num -> num` | Add.
| `+` | `str, any -> str` | Concatenate.
| `+` | `list[int], list[int] -> list[int]` | List concatenate.
| `+` | `list[int], int -> list[int]` | Vectorized addition.
| `+` | `int, list[int] -> list[int]` | Vectorized addition.
| `-` | `num, num -> num` | Subtract.
| `-` | `list[int], list[int] -> list[int]` | List subtraction.
| `-` | `list[int], int -> list[int]` | Vectorized subtraction.
| `-` | `int, lis[int]t -> list[int]` | Vectorized subtraction.
| `*` | `num, num -> num` | Multiply.
| `*` | `list[int], list[int], -> list[int]` | Vectorized multiplication.
| `*` | `list[int], int -> list[int]` | Vectorized multiplication.
| `*` | `int, list[int], -> list[int]` | Vectorized multiplication.
| `^` | `num, num -> num` | Exponent.
| `^` | `list[int], list[int] -> list` | Vectorized exponentiation.
| `^` | `list[int], int -> list[int]` | Vectorized exponentiation.
| `^` | `int, list[int] -> list[int]` | Vectorized exponentiation.
| `/` | `num, num -> num` | Divide.
| `/` | `list, list -> list` | Vectorized division.
| `/` | `list, int -> list[int]` | Vectorized division.
| `/` | `int, list -> list[int]` | Vectorized division.
| `{` | `num -> bool` | Is even?
| `{` | `str -> bool` | Is even length?
| `{` | `list[any] -> bool` | Is even length?
| `}` | `num -> bool` | Is odd?
| `}` | `str -> bool` | Is odd length?
| `}` | `list[any] -> bool` | Is odd length?
| `$` | `any -> bool` | Is number?
| `\` | `any -> bool` | Is list?
| `~` | `any -> bool` | Is string?
| `j` | `num, num -> num` | Join digits (multiplies the second argument by ten, adds the first).
| `j` | `str, num -> num` | String repeat.
| `j` | `num, str -> num` | String repeat.
| `j` | `any, int -> list[any]` | Duplicate `int` times into a list. `0, 3` -> `[0, 0, 0]`
| `j` | `int, any -> list[any]` | Duplicate `int` times into a list. `2, 1` -> `[1, 1]`
| `i` | `str -> int` | Convert to integer if possible.
| `i` | `str -> flt` | Convert to float.
| `i` | `int -> str` | Convert to string.
| `I` | `str -> flt` | Convert to float.
| `I` | `list -> int` | Length.
| `I` | `int -> int` | Length.
| `_` | `-> any` | Peek next input.
| `[` | `-> any` | First input.
| `]` | `-> any` | Second input.
| `E` | `str -> any` | Evaluate as Elixir code.
| ` ` | | Separator.