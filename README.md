# Four-Operation Calculator

A small responsive calculator built for Milestone 5 using HTML, CSS and JavaScript.





## Five test examples

| Test | First number | Second number | Operation | Expected result |
|---|---:|---:|---|---|
| 1 | 12 | 8 | Add | 20 |
| 2 | 15 | 6 | Subtract | 9 |
| 3 | 7 | 5 | Multiply | 35 |
| 4 | 20 | 4 | Divide | 5 |
| 5 | 10 | 0 | Divide | Error: Cannot divide by zero |

Additional validation: leave either field blank and press an operation button. The calculator asks for both numbers.

## What I changed
I completed the JavaScript TODO by reading both input values, checking that they are present and numeric, and converting them with `Number()`. I created four separate arithmetic functions and used a `switch` statement to call the correct function. I also added clear error messages for missing or invalid values and division by zero.

## One thing I learned
I learned how to separate calculations into reusable functions and validate user input before performing an operation. I also learned that division by zero should be handled explicitly instead of allowing an invalid result.

## Files
- `index.html` — complete standalone app, including its CSS and JavaScript.
- `README.md` — run instructions, required checks and five test examples.

