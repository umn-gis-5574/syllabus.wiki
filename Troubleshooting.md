# Common JavaScript Errors

### SyntaxError

##### Formal Definition
Occurs when JavaScript engine encounters tokens or token order that does not conform to the syntax of the language when parsing code.
##### What it means
Oftentimes it means a missing, misplaced, or extra parenthesis or curly brace. JavaScript frequently involves nesting lots of parens and braces within each other, and trying to figure out the problem can be a pain.
##### How to avoid
Avoid brace confusion by using a text editor that will create the opening and closing braces/parens for you as you write.
##### Example
```javascript
myFunction(){alert("hello!"); //missing the closing } after the )
```

### TypeError
### ReferenceError