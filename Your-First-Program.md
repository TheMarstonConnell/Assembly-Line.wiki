So you want to start writing code in Assembly? Well first you have a choice to make... Do you want to code in **Machine Language** (Using only numbers as code) or **Assembler** (A made up assembly style language using letter codes).

## Main components of a program:
Memory - 1000 indexes of simulated computer memory to store both commands and variables you create.\
Accumulator (AC) - Where all addition or subtraction processes are done.\
Multiplier Quotient Register (MQ) - Where all multiplication and division processes are done.\
X Register - An incrementing registry attached to the AC separate from the Y Register.\
Y Register - An incrementing registry attached to the AC separate from the X Register.\
Conditional Codes (CC) - Set by most recent change to any of the AC, MQ, X, Y registers.

## Using the Editor
The editor is where you will type out all your assembly code, the current line you are working on is highlighted and all commands are highlighted in blue, pointers are purple, and comments are a faded green. A full list of commands are elsewhere on the wiki as well as under 'File' -> 'Help' within the editor itself. Pointers are 3 character codes used to mark certain lines for looping (only in Assembler). Once you have a program written you can compile the program to translate it into machine code if not already, and load it into memory.

## Starting in Machine Code
To start we will write a simple program that inputs two numbers from the user and output the sum of the two.

What we need:\
01 is the op-code for input.\
02 is the op-code for output on screen.\
03 is the op-code for loading a number into the ac.\
04 is the op-code for saving a number from the ac.\
07 is the op-code for adding a number to the ac.

So to start we will input 2 numbers:\
01000\
01001

This will overwrite the two input commands in memory with the inputs the user gives them./
Now we will add the mathematic side of the program:\
01000\
01001\
03000 #loads the first input into the ac\
07001 #adds second input to the ac\
04002 #overwrites the third command with the sum

Now all we need is the output statement:\
01000\
01001\
03000 #loads the first input into the ac\
07001 #adds second input to the ac\
04002 #overwrites the third command with the sum\
02002 #outputs the sum

## Starting in Assembler
I always suggest starting with the Machine Code option but if you want to start with Assembler we will be making the same program as the Machine Code quick-start but with Assembler instead. We will write a simple program that inputs two numbers from the user and output the sum of the two.

To start we want to take two inputs:\
inp a #inputs a variable named a\
inp b #inputs a variable named b

Next we need math:\
inp a #inputs a variable named a\
inp b #inputs a variable named b\
lda a #loads a into ac\
add b #adds b to ac\
sta c #stores sum into a variable named c

Now for the final touch, the output statement:\
inp a #inputs a variable named a\
inp b #inputs a variable named b\
lda a #loads a into ac\
add b #adds b to ac\
sta c #stores sum into a variable named c\
out c #outputs sum

## Finishing Up
Now that you are comfortable with the environment and the conventions of the editor, feel free to look at the other examples or complete some of the suggested challenges provided on the wiki. And always remember that all op-codes and references are available within the editor itself. If you have any questions or suggestions, feel free to ask them in the Issue tracker or on my Twitter @MarstonConnell
