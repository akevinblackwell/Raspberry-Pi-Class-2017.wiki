Assignment #2: A Factorial Function

In mathematics, a factorial is defined as any positive integer number times all of the integers below it ending at one.

Examples:

3! = 3 x 2 x 1 = 6

5! = 5 x 4 x 3 x 2 x 1 = 120

Write a function in Python that calculates the factorial of any integer number.  Your program should:

1. Ask for a number.  If the input is invalid, it should report an error and ask again.
2. Call a function that you write called "factorial" and pass it the number from step 1.
3. Print "The factorial of _X_ is _Y_."  where X is the number from step 1 and Y is the result.

example.  "The factorial of 3 is 6."

================================================================
Hint #1: A function that will add 3 to a number looks like this:

# Add function
def add(x):
    x = x + 3
    return x

# Main program
y = int(raw_input())
y = add(y)
print(y)

How can you change this simple function to calculate a factorial?

