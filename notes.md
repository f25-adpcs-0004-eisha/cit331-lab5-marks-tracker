## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

`other()` started at 1 while `nextId()` kept counting because each call to `makeCounter()` creates a new closure with its own private `count` variable.

## Hoisting

Error message: `Uncaught ReferenceError: Cannot access 'isPass' before initialization`

Function declarations are hoisted to the top of their scope and can be called before they are defined, while arrow functions stored in `const` stay in the Temporal Dead Zone until initialized.
## this

In `broken`, `read` is an arrow function which does not have its own `this` binding; writing it as a shorthand method `read() { return this.label; }` binds `this` to the `broken` object.

## Objects and JSON (Task 2)

1. G2 used the spread operator (`{ ...record }`) to create a new shallow copy, whereas G3 (`const same = record`) copied the reference to the exact same object in memory.
2. Arrow functions have no `this` of their own, so `this.label` looks in the outer scope; fix it by defining `read() { return this.label; }` as a regular method.
3. `??` is better when `0` or `""` are valid values (such as 0 marks), because `||` treats them as falsy while `??` only checks for `null` or `undefined`.
4. `SyntaxError`
5. `JSON.stringify()` converts JavaScript objects/arrays into a JSON string to save in `localStorage`, and `JSON.parse()` turns that text back into objects/arrays when loading