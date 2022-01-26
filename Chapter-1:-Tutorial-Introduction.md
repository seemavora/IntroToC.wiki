## 1.1 Getting Started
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
