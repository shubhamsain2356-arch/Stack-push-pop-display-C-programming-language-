#include <stdio.h>
#include <stdlib.h>
#define MAX 10
int element,top=-1,stack[MAX];
void push()
{
if(top==stack[MAX])
{
	printf("overflow\n");
}
else
{
	printf("enter element\n");
	scanf("%d",&element);
	top=top+1;
	stack[MAX]=element;
}
}
void pop()
{
	if(top==-1)
	{
	printf("underflow\n");
	}
	else
{
	printf("deleted element is %d",stack[MAX]);
	top=top-1;
}
}
void display()
{
	if(top==-1)
	{
		printf("nothing to display\n");
	}
	else
	{
	int i;
	for(i=0; i<=top; i++)
	{
		printf("%d",stack[i]);
	}
	}
}
int main()
{
	int choice;
	while(1)
	{
		printf("enter option\n");
		printf("push\n");
		printf("pop\n");
		printf("display\n");
		printf("enter choice\n");
		scanf("%d",&choice);
		switch(choice)
		{
			case 1: push();
			break;
			case 2: pop();
			break;
			case 3: display();
			break;
			default: 
			printf("wrong option\n");
		}
	}
		return 0;
	}
