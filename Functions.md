## Logic
* `And(exp1, exp2...expN)` - performs logical AND on value of expressions.
* `Or(exp1, exp2...expN)` - performs logical OR on value of expressions.
* `Not(exp)` - performs logical NOT on value of expression.

## Data
* `IsBlank(exp)` - checks if expression result is blank value of expression.
* `IsNull(exp)` - checks if expression result is `null` value of expression.
* `IsNumber(exp)` - checks if expression result is NUMBER value of expression.
* `IsText(exp)` - checks if expression result is TEXT value of expression.
* `IsBoolean(exp)` - checks if expression result is BOOLEAN value of expression.

## Math
* `Abs(exp)` - returns absolute value of expression.
* `Floor(exp)` - returns greatest value less than or equal to value of expression.
* `Ceiling(exp)` - returns smallest value greater than or equal to value of expression.
* `Sqrt(exp)` - returns square-root value of expression.

## Conditional
* `If(condition, valueExp, elseExp)`  
  - returns value of `valueExp` if value of `conditionExp` evaluates to true else return value of `elseExp`.  

## Text
* `Text(exp)` - returns TEXT value of expression. Ex. `Text(1+1)` -> `"2"`
* `Contains(text, subText)` - returns true if text contains subText, else false.
* `Regex(text, regEx)` - returns true if text matches regEx.

## WIP

### Date
* Date
* DateValue
* DateTimeValue
* Today
* Now
* Second
* Millisecond
* Day
* Month
* Year