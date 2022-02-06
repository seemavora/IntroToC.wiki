## Variable Names
* only numbers and letters, and '_' counts as a letter, but don't start var names with an _
* upper and lowercase are distinct

## Data Types and Sizes
* char -> single byte (8 bits)
* int -> an integer, size depends on machine
* float -> single-precision floating point
* double -> double-precision floating point
* quantifiers can be applied to these basic types
>> short and long for integers

>> signed or unsigned can be used for char or integer

## Constants
* character constant: is an integer written as one character within single quotes, such as. `'x'`
* value of a character constant is numeric value of the character in the machine's character set
* `\0` represents null character
* string constant: sequence of zero or more characters surrounded by double quotes
>> string constant is an array of characters, and the internal representation has a null character at the end of the string

>> `"x"` is not the same as `'x'`
* enumeration constant: list of constant integer values, `enum boolean {NO, YES}`, by default the first has value of 0, then 1, then 2, unless explicitly stated like `enum months = {JAN = 1, FEB, MAR}`

* constant expression: only involves constants, evaluated during compilation rather than runtime

## Taking Command Line Arguments 
* In the function taking in the requirements add the parameters `int main (int argc, char*argc[])`
* arg c is the number of parameters that are in the argument (by default there is 1 argument which is the file that is running)
* char *argv[] holds the argument(s)
* see the takingInput.c file for the basics of the code 