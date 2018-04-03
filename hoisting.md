[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)


## How it works

* variable and function declarations are moved to the top of their containing scope
* in the __compile__ phase (aka, __lexing__ phase), scopes are defined and variable and function declarations are put into memory at the top of their scopes
* function __declarations__ are hoisted, function __expressions__ are not
* function declarations are hoisted above variable declarations

## Tips

* declare all of your variables at the top of their scopes
* try to also define functions at the top of their scopes