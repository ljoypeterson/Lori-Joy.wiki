SOURCE:https://www.geeksforgeeks.org/python-if-else/
VIDEO REFERENCE: https://www.youtube.com/watch?v=FvMPfrgGeKs

### ### Syntax of If Statement in Python

Here, the condition after evaluation will be either true or false. if the statement accepts boolean values – if the value is true then it will execute the block of statements below it otherwise not.

#if syntax Python

if condition:
   # Statements to execute if
   # condition is true


### ### Python If Else Statement

The if statement alone tells us that if a condition is true it will execute a block of statements and if the condition is false it won’t. But if we want to do something else if the condition is false, we can use the else statement with the if statement Python to execute a block of code when the Python if condition is false. 

if (condition):
    # Executes this block if
    # condition is true
else:
    # Executes this block if
    # condition is false


### ### Python Nested If Statement

A [nested if](https://www.geeksforgeeks.org/nested-if-statement-in-python) is an if statement that is the target of another if statement. Nested if statements mean an if statement inside another if statement.

Yes, Python allows us to nest if statements within if statements. i.e., we can place an if statement inside another if statement.

### ### Python Elif
Here, a user can decide among multiple options. The if statements are executed from the top down.

As soon as one of the conditions controlling the if is true, the statement associated with that if is executed, and the rest of the ladder is bypassed. If none of the conditions is true, then the final “else” statement will be executed.
if (condition):
    statement
elif (condition):
    statement
.
.
else:
    statement


