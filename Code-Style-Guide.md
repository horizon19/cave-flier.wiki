# Code Style

## Variable naming
---
- All variables should be named using camelCase.
- Hungarian notation is strictly forbidden ex. btnSelect, boolIsPlaced, etc...
- Private variables should not include an underscore such as `size_t currentVal_` or `int _prime` this is
from C style scoping before there were objects to denote private and as such it isn't needed when objects have actual private tags
- Reference types should be declared as `Marine& m` as opposed to `Marine &m`
- Pointer types should be declared as `Marine *m` as opposed to `Marine* m`
- At no pointer should pointers or references be declared as `Marine * m`

## Braces and Indenting
---
- space between if and first parentheses
- space after last parentheses and opening brace
- brace on the same line as the if
- same goes for all other flow control
- else encapsulated by a brace on either side on the same line with spaces either side

### Dont use tabs ever period. Use 4 spaces!
all major IDEs support pressing tab but writing 4 spaces

```
if (stuff == otherStuff) {
    doStuff();
} else {
    dont();
}
```

- the elements inside of for loops must be spaced as follows

```
for (int i = 0; i < 10; ++i) {
    doStuff();
}
```

- the cases in switch statements follow the same increase in indentation levels as other braces
- breaks go on the same level as the code inside the case
- switches must have it stated that a fall through is intentional

```
switch (i) {
    case 5:
        stuff();
        break;
    case 6:
        otherStuff();
        break;
    case 7:
        moreStuff();
        //intentional fall through
    default:
        thing();
        break;
}
```

## Comments
---
- Block style comments with author, date, and description of the function are now required 
``` 
    /**
     * Date: Mar. 17, 2017
     * Author: Bob Foo Bar
     * Function Interface: void insertCharacter(Character &character)
     * Description: 
     * Adds a character to the character map. 
     */
```

- quick notes saying what you did can be single line comments

```
    //my quick note
```

- for documentation use double * multi line comments

``` 
    /**
     *Some Documentation
     */
```

- single line comments go before the statement they are about

```
    //this checks if thing is true
    if (thing) {
        ...
```

- the exception to the single line comments is for switches. switches should have clear enough cases that this 
    is not needed but in the event that a case does need commenting comment on the case line
- switches must have it stated that a fall through is intentional

````
    switch(getchar()){
        case 'x'://for some reason i needed to state here
            break;
        case 7:
            moreStuff();
            //intentional fall through
        default:
            thing();
            break;
    }
```
