[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)

* also known as type conversion or typecasting
* the transfer of data from one type to another
* only three types of conversion
  * to string
  * to boolean
  * to number

## Explicit type coercion
* when the developer intentionally converts between types
* eg, `Number(value)`

## Implicit type coercion
* when values are converted between different types automatically
* usually happens when trying to use an operator on values of different data types
* eg, `2 == 'two'` 

### String conversion
* triggered by `+` operator when any operand is a string
```
123 + ''  // => '123'
```

### Boolean conversion
* happens in logical context or is triggered by logical operators (`||`, `&&`, `!`)
```
if (2) { ... }  // logical context
!!2  // logical operator
```
* `||` and `&&` do boolean conversions internally but will actually return the value of original operands
```
const x = 'hello' && 123  // x === 123
```

### Number conversion
* triggered by
  * comparison operators (`>`, `<`, `<=`, `>=`)
  ```
  4 > '5' // => false
  ```

  * bitwise operators (`|`, `&`, `^`, `~`)
  ```
  true | 0 // => 1
  ```

  * arithmetic operators (`-`, `+`, `*`, `/`, `%`)
  ```
  5 / null // => Infinity
  ```

  * unary `+` operator
  ```
  +'123' // => 123
  ```

  * loose equality operators (`==`, `!=`)
  ```
  123 != '123' // => false
  ```
* strings get trimmed of whitespace, then converted
  * if the trimmed string does not represent a valid number, gets converted to `NaN`
* `null` => `0`
* `undefined` => `NaN`
* numeric conversion does __not__ happen if one of the operands of a `==` comparison is `null` or `undefined`
  * `null` and `undefined` only `==` each other
* `NaN` does not equal anything, even itself
