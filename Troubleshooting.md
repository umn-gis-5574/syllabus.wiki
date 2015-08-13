# Common JavaScript Errors

## Format: 

    - Name
        - Official definition
        - What it may indicate is wrong with your code
        - Example
        - How to avoid errors like this

- SyntaxError
  - Occurs when JavaScript engine encounters tokens or token order that does not conform to the syntax of the language when parsing code.
  - Oftentimes it means a missing, misplaced, or extra parenthesis or curly brace. JavaScript frequently involves nesting lots of parens and braces within each other, and trying to figure out the problem can be a pain.
```javascript
myFunction(){alert("hello!"); //missing the closing } after the )
```
  - Avoid brace confusion by using a text editor that will create the opening and closing braces/parens for you as you write.

- TypeError
- ReferenceError