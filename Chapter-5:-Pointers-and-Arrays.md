## Pointers and Addresses
* pointer is a variable that contains the address of a variable 
* pointers express a way to express a computation, lead to more compact and efficient code 
* `&` gives the address of an object. so `p = &c` assigns address of c to variable p ( p points to c ) 
* `&` applies to objects in memory, variables and arrays not expressions, constants, or register variables
* `*` is dereferencing operator, and when applied to a pointer it access the object that the pointer points to. 


If ip points to an integers x, than `*ip` can occur in any context where x could. 

## Writing the Swap Function in C
* 