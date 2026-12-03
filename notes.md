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
## Sorting

Sorting `records` directly without spreading (`[...records]`) mutates the original state array in place, causing view changes to permanently alter the underlying data order.
## Validation

Regex anchors (`^` and `$`) ensure the entire input string matches the pattern from start to finish rather than allowing invalid extra characters before or after a valid substring (such as `123CIT331`).
## Storage and security

1. `loadRecords()` filters stored items using `isValidRecord()`, which rejected the malicious `<img ...>` course name because it failed `/^[A-Z]{3,4}\d{3}$/`.
2. Validating data on load (`isValidRecord`) prevents corrupted/malicious data from entering state, and using `textContent` instead of `innerHTML` ensures strings are rendered as plain text rather than executable HTML (preventing XSS).
3. Client-side validation can always be bypassed using DevTools or direct HTTP requests, so a real backend server must always re-validate incoming data.
## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | `double(4)` returned `undefined` | Arrow function used `{}` without `return` | Removed `{}` for implicit return: `(n) => n * 2` |
| 2 | `sortNumbers` returned `[1,10,100,9]` | Default `.sort()` sorts alphabetically as text | Added numeric compare function `.sort((a, b) => a - b)` |
| 3 | `isPass(50)` returned `false` | Used `>` instead of `>=` | Changed to `percentage >= 50` |
| 4 | `total([1,2,3])` returned `null` | Loop used `<=`, reading `undefined` past end | Changed `i <= numbers.length` to `i < numbers.length` |
| 5 | `average([])` crashed with TypeError | `reduce` had no initial value on empty array | Returned `0` for empty array and added `0` initial value |
| 6 | `removeId` kept all items | Used assignment `=` instead of `!==` | Changed to `item.id !== id` |
| 7 | `cheapNames` returned `undefined` | `.forEach()` returns `undefined` | Replaced `.forEach()` with `.map(i => i.name)` |
| 8 | `withMarks` changed original object | `const copy = record` copied the reference | Used spread `{ ...record, obtained: marks }` |
| 9 | `parseOrEmpty("not json")` threw SyntaxError | `JSON.parse` throws on invalid JSON | Wrapped in `try/catch` returning `[]` |
| 10 | `isCourseCode("CIT3315")` returned `true` | Regex missed `^` and `$` anchors | Added anchors: `/^[A-Z]{3}\d{3}$/` |