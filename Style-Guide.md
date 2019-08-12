* No semicolons
  * *Rationale*: Semicolons are only needed in a few edge cases that will be caught by prettier/TypeScript at compile time. Semicolons add unneeded cognitive load and typing strain with little benefit. Furthermore, not using semicolons fosters a more concise and simple coding style
* No trailing commas
  * *Rationale*: Mostly an aesthetic preference, but why to add an extra character when it's not needed?
* No `class` or `interface`
  * *Rationale*: We favor a functional style that avoids mutation, so classes are not really needed. Instead, we take advantage of [TypeScript advanced types](https://www.typescriptlang.org/docs/handbook/advanced-types.html) to create immutable data structures. Because of this, we consider `type` to be more idiomatic and descriptive than `interface`
* No `var`
  * *Rationale*: `var` was never a good idea
* No `let`
  * Unless you **really** need it. This is might be the case when you are trying to capture an async response, as `const` cannot be initialized after declaration. In this case, you'll need to use the prefix `lazy` when naming the variable
  * *Rationale*: `const` will suffice unless you need lazy/async initialization. Instead of going esoteric to fully avoid mutations and side effects, we draw inspiration from Kotlin and take advantage of [eslint-plugin-functional](https://github.com/jonaskello/eslint-plugin-functional)'s ingorePattern rule to allow this particular case when naming the variable with the prefix `lazy`
* No mutations
  * Seriously!
    * If you **really** **really** need to mutate anything, you'll need to use the `mutable` prefix when naming the variable
    * *Rationale*: All types, arrays and objects require the `readonly` modifier. This works similar to `Object.freeze` so that we don't depend on external dependencies to ensure immutability. However, there might be cases in which mutation offers a safe advantage (i.e. better performance). We have taken a pragmatic standpoint and included the possibility of omitting `readonly` by prefixing the variable name with `mutable`, thus making intent clear.
* Minimize the use of `if` constructs
  * Prefer `?` to `if`
  * Prefer `switch` to `if`
  * Prefer no braces `if` oneliners over baroque, ornate `if`s when possible
  * *Rationale*: `if` constructs encourage convoluted code. By using oneliners or the conditional operator, we enforce leaner, simpler and better organized code. `switch` is thoroughly used for pattern matching and should be enough to handle more complex logic
* Use functional methods instead of `for`/`while` loops
  * *Rationale*: `for` and `while` are inherently OOP constructs that require mutability
* Prefer `async`/`await`
  * *Rationale*: `async`/`await` make for cleaner code and play well with `const`, allowing asynchronous initialization without the need to use a `lazy` let. Sadly, React hooks can't easily be made `async`, so it might be preferable to use old plain promises inside them 
