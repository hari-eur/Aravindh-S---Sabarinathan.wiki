Welcome to the Aravindh-S---Sabarinathan wiki!

1. The code written in c language is called source code , the Source code on compilation generates a excecutable file (a.out) if its error free , On running the a.out file , the output of the program is reached.
 
3. #include <stdio.h>

int main()
{
int num,fun,add,sub,mul,rem,inc;
float divi;
printf("Enter a number 1:");
scanf("%d",&num);
printf("Enter a number 2:");
scanf("%d",&fun);
add = num+fun;
printf("Addition=%d\n",add);
sub = num-fun;
printf("Subraction=%d\n",sub);
mul = num*fun;
printf("Multiplition=%d\n",mul);
divi = num/fun;
printf("Divition=%f\n",divi);
rem = num%fun;
printf("Remainder=%d\n",rem);
inc = num++; //
printf("The inc = %d\n",inc);
inc = num++;
printf("The inc = %d\n",inc);
inc = --num;
printf("The inc = %d\n",inc);
inc = num--;
printf("The inc = %d\n",inc);
int lan = num && fun;
printf("The AND Op = %d\n",lan);
lan = num || fun;
printf("The OR Op = %d\n",lan);
int val = !num;
printf("The NOT value = %d\n",val);
return 0;
}

Output:
Enter a number 1: 20
Enter a number 2: 5
Addition : 25
Subraction : 15
Multiplication : 100
Division : 4.0000
Remainder : 0
The inc : 20
The inc : 21
The inc : 21
The inc : 21
The AND Op : 1
The OR Op : 1
The NOT : 0