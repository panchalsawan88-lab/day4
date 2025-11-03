# day4
//Write a program to swap two numbers without using a third variable.




#include <stdio.h>

int main() {
    int a, b;

    // Input two numbers
    scanf("%d %d", &a, &b);

    // Swap without third variable using arithmetic operations
    a = a + b;
    b = a - b;
    a = a - b;

    // Display swapped values
    printf("After swap: %d %d\n", a, b);

    return 0;
}
