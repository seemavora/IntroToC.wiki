## Getting Started
### Running your first program:
1. Create a file name hello.cc
`#import <stdio.h>

int main(){
    printf("Hello, World! \n");
    return 0;
}`
> `#include <stdio.h` tells the compiler to include information about the standard input/output library; and is included in a lot of C source files
> `\t` is for tab 
> `\b` is for backspace
> `\"` is for "
> `\\` is for backslash
2. To Run the program: run `make hello` . This command will compile the program and make sure there isn't any issues with your code. 
3. Run `./hello` 



### Rules about the **main** function
* Every program in C must have a main function
* Main will usually call other functions to help perform its job

### Data Types
- char, int, float, long, double: precision floating point 

### Arguments
`printf("%d\t%d\n", fahr, celsius)`
> A statement like this allows for 2 integers to be printed separated by a tab and followed by a new line. 
* %d : print as a decimal integer
* %6d print as a decimal integer, at least 6 characters wide
* %f print as a float
* %6f print as a floating point, at least 6 characters wise
* %.2f print as a floating point, 2 characters after decimal point
* %6.2f print as floating point, 6 wide, 2 after decimal point


### Symbolic Constants
Symbolic constants are defined by the `#define` statement. Constants are typically in all CAPS. 

## Character Input and Output
* **Text stream**: sequence of characters divided into lines; each line consists of zero or more characters followed by a newline character
* `c = getchar();` -> reads the next input character from a text stream and returns that as its value
* `putchar(c); prints the contents of the integers variable c as a character get
* `EOF` is an integer defined in <stdio.h>, but the specific numeric value doesn't matter -> just can't be the same as char val
 >> To signal EOF: press Ctrl D [More information regarding EOTL here. ](https://stackoverflow.com/questions/10720821/im-trying-to-understand-getchar-eof#:~:text=getchar()%20is%20a%20function,(i.e.%2C%20a%20file).)

### Key Notes 
> `==` in C is the same as is "is equal to", typically used when other programming languages use `=`

> ' ' (single quotes): represent an integer value equal to the numerical value of a character 
>> 'A' is a character constant = ASCII value of 65. 

## Arrays 
* `int ndigit[10];` initializes a array of 10 integers

## Functions
`return-type function-name(parameter declarations (if needed)){
declaration statements
}`
* functions can appear in any order, and functions can't be split between files
* function prototype: in C you need to declare the functions -> and that declaration much match the actual u function 

## External Variables and Scope
* The variables in main are private or local to main, since they are declared in main, no other function has access
>>> these are local variables or automatic variables
* external variables can be used amongst various functions, they retain their values even after the functions that set them have returned
* external variables must be defined exactly once, outside of the function
* use keyword `extern` in order to use a external variable, for example `exter char x` 


