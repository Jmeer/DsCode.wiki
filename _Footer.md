#include<stdio.h>
#inclidw<conio.h>
Int main()
{
Int n=4,f;
f=fact(n);
print("factorial of %d is %d",n,f);
}
int fact(int n)
{
if(n==1)
return 1;
else
return n*fact(n-1);
}