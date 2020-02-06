# Memory Manager
This memory manager is designed to be used while debugging code, it introduces a lot of overhead and is not designed for speed.

## Manager
The manager class is central to the use of the memory manager; it keeps instances of all heaps and provides an interface to create new heaps. However, most interactions with the memory manager will be done using the provided macros.

## Heaps
Currently a single heap is implemented, the free allocation heap, this acts the same as if you had used the new keyword but adds debugging information.

## Allocating memory
To allocate memory there are operator overloads of the new operator, however it is easier to use the macros. The code takes advantage of a macro overloading trick so both implementations can be accessed using the `OSE_NEW(...)` macro.

The two macros are defined as:

`#define OSE_NEW_1(x) new(__LINE__, __FILE__) x`

`#define OSE_NEW_2(x, heap) new(__LINE__, __FILE__, heap) x`

The first simply allocates memory for a type x, the second allows you to specify a heap name on which to allocate it. Here are some examples.

`int* pA = OSE_NEW(int);`

`int* pB = OSE_NEW(int, "numbers");`