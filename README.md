# program-41
#include <stdio.h>
#include <math.h>
int main()
{
    int num, first, last, digits, pow10, middle, swapped;
    printf(" Enter a number :");
    scanf("%d", &num);
    if (num < 10)
    {
        printf("%d", num);
        return 0;
    }
    last = num % 10;  
    digits = (int)log10(num);
    pow10 = (int)pow(10, digits);   
    first = num / pow10;            
    middle = num % pow10;           
    middle = middle / 10;           
    swapped = last * pow10 + middle * 10 + first;
    printf("%d", swapped);
    return 0;
}
