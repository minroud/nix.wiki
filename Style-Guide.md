* No semicolons
* No trailing commas
* No `class`
* No `interface`
* No `var`
* No `let`
  * Unless you **really** need it. This is might be the case when you are trying to capture an async response, as `const` cannot be initialized after declaration. In this case, you'll need to use the prefix `lazy` when naming the variable
* No mutations
  * **Seriously!**
      *If you **really** **really** need to mutate anything, you'll need to use the `mutable` prefix when naming the variable
* Prefer ternary operators to `if`
* Prefer `switch` to `if`
* Prefer no braces `if` oneliners over baroque, ornate `if`s when possible
* Use functional methods instead of for/while loops
* Prefer async/await
