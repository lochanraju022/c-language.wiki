Welcome to the c-language wiki!
#include<stdio.h>
int main()
{
	int a=10;
	int b=20;
	printf(" the unswapped values are %d %d\n",a,b);
	b=b+a;
	a=b-a;
	b=b-a;
	printf("the swapped values are %d %d",a,b);
	return 0;
}