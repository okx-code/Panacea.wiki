| Token | Spec | Function |
|-------|------|----------|
| `p` | `num ->` | Print as ASCII character without newline |
| `p` | `str ->` | Print string without newline |
| `p` | `any ->` | Inspect and print |
| `P` | `num ->` | Print number without newline |
| `P` | `str ->` | Print string with newline |
| `P` | `list[any] -> list[any]` | Pop; remove the first element |
| `o` | `num -> str` | Convert to ASCII character |
| `o` | `list[any] -> list[any]` | Unique. |
| `o` | `str -> list[str]` | Suffixes; `ab` -> `[a, ab]`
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
| `>` | `list[any] -> any` | Head; get the first element.
| `<` | `num -> num` | Decrement.
| `<` | `str -> str` | Dextend; remove the last character.
| `<` | `list[any] -> any` | Tail; get the last element.
| `R` | `num -> list[num]` | 1-indexed range: `1..num`
| `r` | `num -> list[num]` | 0-indexed range: `0..num`
| `R` | `str -> list[str]` | Prefixes; `ab` -> `[ab, a]`
| `r` | `str -> list[str]` | Characters; `ab` -> `[a, b]`
| `b` | `list[any] -> list[any]` | Reverse.
| `b` | `str -> str` | Reverse.
| `b` | `int -> int` | Reverse.
| `b` | `flt -> str` | Reverse.
| `g` | `-> bool` | Random; `true` or `false`, with 50% chance for each
| `e` | `list[any] -> fun(any -> any) -> list[any]` | Map; call the function on the next line with each element in the list |
| `e` | `flt -> int` | Add one if whole number, otherwise round up.
| `a` | `list[any] -> fun(any -> bool) -> bool` | Any; call the function on the next line with each element in the list. If any return true, `true`. Otherwise, `false`.
| `a` | `flt -> int` | Subtract one if whole number, otherwise round down.
| `f` | `list[any] -> fun(any -> bool) -> list[any]` | Filter; keep elements on which the function returns true.
| `u` | `any -> any, any, any` | Run and swap with input; Run the function on the next line and push that to the stack with the first input and the initial value. |
| `w` | `any -> fun(any -> any) -> any` | Run the function on the next line with the top of the stack until the value does not change.
| `n` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 0-indexed.
| `N` | `num -> fun(num -> bool) -> num` | Nth-that-matches; `num`th number for which the function returns true. 1-indexed.
| `s` | `list[num] -> num` | Sum.
| `s` | `int -> int` | Sum of digits.
| `d` | `list[num] -> num` | Product.
| `d` | `num ->  num` | Product of digits.
| `d` | `str -> str` | Last character.
| `!` | `any -> bool` | True if `any` is `false` or `nil`, false otherwise.
| `?` | `any -> bool` | Coerce to boolean; False if `any` is `false` or `nil`, true otherwise. Equal to `!!`.
| `=` | `any, any -> bool` | Equal? `==`
| `:` | `any, any -> bool` | Exactly equal? `===`
| `;` | `any, any -> bool` | Boolean and.
| `l` | `num -> num` | Absolute.
| `l` | `list[num] -> list[num]` | Vectorized absolute.
| `l` | `str -> bool` | Is palindrome? (ie, the string is equal to itself reversed)
| `l` | `list[str] -> list[bool]` | Vectorized: Is palindrome?
| `q` | `num -> num` | Square root.
| `q` | `list[any] -> list[any]` | Tail; get all elements except the first.
| `q` | `str -> str` | Tail; get all characters except the first.
| `+` | `str, num -> num` | String repeat.
| `+` | `num, str -> num` | String repeat.
| `+` | `str, str -> str` | Concatenate.
| `+` | `list[num], list[num] -> list[num]` | Vectorized addition.
| `+` | `num, num -> num` | Add.
| `+` | `list[num], int -> list[num]` | Vectorized addition.
| `+` | `int, list[num] -> list[num]` | Vectorized addition.
| `-` | `num, num -> num` | Subtract.
| `-` | `list[num], list[num] -> list[num]` | Vectorized subtraction.
| `-` | `list[num], num -> list[num]` | Vectorized subtraction.
| `-` | `num, list[num] -> list[num]` | Vectorized subtraction.
| `*` | `num, num -> num` | Multiply.
| `*` | `list[num], list[num], -> list[num]` | Vectorized multiplication.
| `*` | `list[num], int -> list[num]` | Vectorized multiplication.
| `*` | `num, list[num], -> list[num]` | Vectorized multiplication.
| `*` | `list[any], any -> list[any]` | Concatenate.
| `*` | `any, list[any] -> list[any]` | Concatenate.
| `^` | `num, num -> num` | Exponent.
| `^` | `list[num], list[num] -> list` | Vectorized exponentiation.
| `^` | `list[num], int -> list[num]` | Vectorized exponentiation.
| `^` | `int, list[num] -> list[num]` | Vectorized exponentiation.
| `/` | `num, num -> num` | Divide.
| `/` | `list[num], list[num] list[num]` | Vectorized division.
| `/` | `list[num], num -> list[num]` | Vectorized division.
| `/` | `num, list[num] -> list[num]` | Vectorized division.
| `m` | `num -> bool` | Is prime?
| `z` | `num -> list[num]` | Prime factors.
| `k` | `int -> list[int] | Digits: 123 -> [1, 2, 3]
| `k` | `list[int] -> int` | Undigits: [1, 2, 3] -> 123
| `@` | `list[any] , int` | Get the array element at index.
| `@` | `int, list[any]` | Get the array element at index.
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
| `j` | `any, int -> list[any]` | Duplicate `int` times into a list. `0, 3` -> `[0, 0, 0]`
| `j` | `int, any -> list[any]` | Duplicate `int` times into a list. `2, 1` -> `[1, 1]`
| `j` | `list[str], list[str] -> list[str]` | List concatenate.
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