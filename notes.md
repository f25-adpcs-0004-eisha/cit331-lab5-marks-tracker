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