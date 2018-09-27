This article are some tips for those who are familiar with bitwise operations in c/c++.
Bitwise operations are rarely used in application programming but has versatile applications in systems programming.
As c++ being a superset of c, it supports AND(&), OR(|), NOT(~), XOR(^), LEFTSHIFT(<<), RIGHTSHIFT(>>) which are exactly same as the bitwise operators in c.
These operations are very fast compared to arithmetic operations.
### Multiplicating with 2
Multiplicating a number with 2 gives the same result as shifting a single bit position.
	
    int a = 10;
    cout<<(a<<1)<<endl;

this code will give output 20 as the leftshifting single position is effectively same as multiplicating with 2.
(10 = 1010 in binary will be changed to 10100 after shifting one position to left which is 20 in binary)
so we can multiply a number with any power of 2 by shifting the number as much bits as the power of 2.

### Division by 2
As we seen in the multiplication with 2 section, Division is just the opposite, Just shift the number a bit right.
    
    int a = 10;
    cout<<(a>>1)<<endl;

this code will give output 5 as the rightshifting single position is effectively same as dividing it with 2.
likewise we can divide any number with nth power of 2 by shifting it n bits right.

### Check a number is a power of 2

A number n is a power of 2 if it returns zero when it is &'ed with n-1.
so, the following code will print 1 if a is a power of 2 else, zero will be printed.

    int a = 18;
    cout<<!(a&(a-1))<<endl;

### Odd or even check
A number is even, when it last bit is zero and odd when the last bit is one. so if the number is &'ed with 1, it would return 1, only when it is odd .

    int a = 21;	
    cout<<(a&1)<<endl;

So, the above code will print 1 only when the number a is odd and it will print 0 only when its even.
### Swap 3 variables without using temporary variable
we can swap 2 variables without the 3rd variable using arithmetic operators like below code

    int a = 4;
    int b = 8;
    a = a+b;
    b = a-b;
    a = a-b;

the addition and subtraction operations can be replaced with ^ operation and it will work like charm.

    a = a^b;
    b = a^b;
    a = a^b;

### Rotating a nibble in a byte.
if we want to swap first and last nibble of a byte, just left shift the byte by four places and bitwise 'or' it with the four byte right shifted result. 

    char a = 0xAF;
    char swapped = (a<<4)||(a>>4);
	