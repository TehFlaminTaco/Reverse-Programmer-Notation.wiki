Flow of Control in RProgN is handled through specific functions which push the read pointer to various parts of the script. As per default, the functions “if”, “while”, “for”, “function”, and “else” (yes, else is a function) will push the pointer ahead of the matching ‘end’ or ‘else’. When encountered, the functions themselves determine the correct information, such as the case for ‘for’ statements, and the ‘(i=a; i<=b; i+=c)’ values for the for loop, and will either continue reading if it should, or shunt to the matching else/end if it should do that instead.

##‘if’ statements
The If statement simply peeks the top of the stack, checks if it’s a truthy value, and will either continue reading the script, or shunt to the matching else/end otherwise.
##‘while’ statements
While statements work exactly like the if statement, except when they encounter their matching end, they return to the while statement, and check the top of the stack again, and will repeat this until the top of the stack is falsey when encountering the while.
##‘for’ statements
When a for statement is encounted, the top 3 values of the stack are popped.
In order from top to bottom, the values are ‘a’, ‘b’, and ‘c’.
An iterator is created, starting at value a, until and including value b, it will increment by c each loop, which may be negative or 0. In each iteration, the value of the iterator is pushed to the top of the stack.
##‘else’ statement
The else statement, or more accurately, function, will regardless of contents, jump to the matching end.  As the else statement is usable in all flow of control functions, it’s possible to use it to define an, ‘After this is finished, do this’ type statement. Yet it’s hardly useful for anything other than if statements.
