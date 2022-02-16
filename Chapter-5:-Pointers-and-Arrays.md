## Pointers and Addresses
* pointer is a variable that contains the address of a variable 
* pointers express a way to express a computation, lead to more compact and efficient code 
* `&` gives the address of an object. so `p = &c` assigns address of c to variable p ( p points to c ) 
* `&` applies to objects in memory, variables and arrays not expressions, constants, or register variables
* `*` is dereferencing operator, and when applied to a pointer it access the object that the pointer points to. 


If ip points to an integers x, than `*ip` can occur in any context where x could. 
## Pointers and Function Arguments

### Writing the Swap Function in C
* C uses pass by reference: a copy of the address of the actual parameter is stored
* see passbyValue.c for the example on swapping variables the right way using pointers vs not using pointers


Pointer arguments enable a function to access and change objects in the function that called it -> this is seen in the swap function as well. 

## Pointers and Arrays
* In C, pointers and arrays share a strong relationship
* array subscripting can be done with pointers -> pointers will be generally faster 
* ` int *pa

pa = &a[0];` 


