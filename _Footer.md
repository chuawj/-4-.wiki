#스터디 0331

```c
#include <stdio.h>
#include <conio.h>
int main()
{
    int run = 1;
    while (run)
    {
        printf("문자를 입력하세요(종료 : q) : ");
        char c = _getch();
        if (c == 'q')
            run = 0;
        printf("Hello! : %c\n", c);
    }
}

#include<stdio.h>
int main()
{
    if(1)
    {
        printf("Hello True\n");
    }
    if(0)
    {
        printf("Hello False\n");
    }
}

#include<stdio.h>
int main()
{
    int n1=1;
    int n2=2;

    printf("%d+%d=%d\n", 1, 2, 3);
    printf("%d+%d=%d\n", 1, 2, 1+2);
    printf("%d+%d=%d\n", n1, n2, n1+n2);
    int r=n1+n2;
    printf("%d+%d=%d\n", n1, n2, r);
}

#include<stdio.h>
int main()
{
    char c=10;
    short s=10;
    int n=10;
    long l=10;
    float f=10;
    double d=10;

    printf("%d : %d\n", sizeof(char), sizeof(c));
}

#include<stdio.h>
int main()
{
    char c=10;
    short s=10;
    int n=10;
    long l=10;
    float f=10;
    double d=10;

    printf("%d : %d\n", sizeof(char), sizeof(c));
    printf("%d : %d\n", sizeof(short), sizeof(s));
    printf("%d : %d\n", sizeof(int), sizeof(n));
    printf("%d : %d\n", sizeof(long), sizeof(l));
    printf("%d : %d\n", sizeof(float), sizeof(f));
    printf("%d : %d\n", sizeof(double), sizeof(d));
}

#include<stdio.h>
int main()
{
    int n=10;
    printf("%d : %d\n", sizeof(int), sizeof(n));
    printf("%p : %d\n", &n, n);
    printf("%p : %d\n", &n+1, n+1);
}

#include <stdio.h>
int main()
{
    int a = 10;
    int b = 5;

    if (a < b)
    {
        printf("Hello True\n");
    }
    else
    {
        printf("Hello False\n");
    }
}

#include <stdio.h>
int main()
{
    int a = 10;
    int b = 5;

    if (a < b)
        printf("Hello True\n");
    else
        printf("Hello False\n");
}

#include <stdio.h>
int main()
{
    switch(2)
    {
        case 1:
        printf("A : %d\n", 1);
        break;
        case 2:
        printf("B : %d\n", 2);
        break;
        case 3:
        printf("C : %d\n", 3);
        break;
    }
}

#include <stdio.h>
int main()
{
    switch(5)
    {
        case 1:
        printf("A : %d\n", 1);
        break;
        case 2:
        printf("B : %d\n", 2);
        break;
        case 3:
        printf("C : %d\n", 3);
        break;
        default:
        printf("defualt\n");
        break;
    }
}

#include <stdio.h>
int main()
{
    int n=2;
    switch(n)
    {
        case 1:
        printf("A : %d\n", 1);
        break;
        case 2:
        printf("B : %d\n", 2);
        break;
        case 3:
        printf("C : %d\n", 3);
        break;
        default:
        printf("defualt\n");
        break;
    }
}

#include <stdio.h>
#include<conio.h>
int main()
{
    switch(_getch()-'0')
    {
        case 1:
        printf("A : %d\n", 1);
        break;
        case 2:
        printf("B : %d\n", 2);
        break;
        case 3:
        printf("C : %d\n", 3);
        break;
        default:
        printf("defualt\n");
        break;
    }
}

#include <stdio.h>
int main()
{
    for(int i=1; i<=5; ++i)
    {
        printf("int : %d\n", i);
    }
}

#include <stdio.h>
int main()
{
    for(int i=1; i<=5; ++i)
    {
        printf("int : %d\n", i);
    }
}

#include <stdio.h>
int main()
{
    for(int i=0; i<5; ++i)
    {
        printf("int : %d\n", i);
    }
}

#include <stdio.h>
int main()
{
    int i =0;
    while(i<5)
    {
        printf("int : %d\n", i);
        ++i;
    }
}

#include <stdio.h>
int main()
{
    while(1)
    {
        printf("문자를 입력하세요(종료 : q) : ");
        char c = _getch();
        if(c=='q')
        break;
        printf("Hello! : %c\n", c);
    }
}
```