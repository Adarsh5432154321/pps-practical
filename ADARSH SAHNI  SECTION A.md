



### &#x20;                            PPS

### ADARSH SAHNI

SECTION A 

STUDENT ID 26101007



BRANCH .BETECH 















1\. Write and execute simple C programs using variables, data types, input/output statements, and arithmetic operators (e.g., Calculator, Area Calculator, Unit Converter)





\#include <stdio.h>



int main()

{

&#x20;   float a, b;



&#x20;   printf("Enter first number: ");

&#x20;   scanf("%f", \&a);



&#x20;   printf("Enter second number: ");

&#x20;   scanf("%f", \&b);



&#x20;   printf("\\n Addition = %.2f", a + b);

&#x20;   printf("\\nSubtraction = %.2f", a - b);

&#x20;   printf("\\nMultiplication = %.2f", a \* b);



&#x20;   if (b != 0)

&#x20;       printf("\\nDivision = %.2f", a / b);

&#x20;   else

&#x20;       printf("\\nDivision is not possible");



&#x20;   return 0;

}







2 Develop programs using loops (for, while, do-while) to generate multiplication tables, factorial, Fibonacci series, prime numbers, and pattern printing.











int main()

{

&#x20;   int n, i;



&#x20;   printf("Enter a number: ");

&#x20;   scanf("%d", \&n);



&#x20;   for(i = 1; i <= 10; i++)

&#x20;   {

&#x20;       printf("%d x %d = %d\\n", n, i, n\*i);

&#x20;   }



&#x20;   return 0;

}







3 Develop programs for searching (Linear Search) and sorting (Bubble Sort) on student marks or other datasets.



\#include <stdio.h>



int main() {

&#x20;   int a\[100], n, key, i, found = 0;



&#x20;   printf("Enter number of elements: ");

&#x20;   scanf("%d", \&n);



&#x20;   printf("Enter array elements:\\n");

&#x20;   for(i = 0; i < n; i++) {

&#x20;       scanf("%d", \&a\[i]);

&#x20;   }



&#x20;   printf("Enter element to search: ");

&#x20;   scanf("%d", \&key);



&#x20;   for(i = 0; i < n; i++) {

&#x20;       if(a\[i] == key) {

&#x20;           printf("Element found at position %d", i + 1);

&#x20;           found = 1;

&#x20;           break;

&#x20;       }

&#x20;   }



&#x20;   if(found == 0)

&#x20;       printf("Element not found");



&#x20;   return 0;

}





4 Develop applications using structures to manage records such as Student Information, Employee Details, or Library Books

\#include <stdio.h>



struct Student

{

&#x20;   int roll;

&#x20;   char name\[50];

&#x20;   float marks;

};



int main()

{

&#x20;   struct Student s;



&#x20;   printf("Enter Roll Number: ");

&#x20;   scanf("%d", \&s.roll);



&#x20;   printf("Enter Name: ");

&#x20;   scanf("%49s", s.name);



&#x20;   printf("Enter Marks: ");

&#x20;   scanf("%f", \&s.marks);



&#x20;   printf("\\n--- Student Details ---\\n");

&#x20;   printf("Roll Number: %d\\n", s.roll);

&#x20;   printf("Name: %s\\n", s.name);

&#x20;   printf("Marks: %.2f\\n", s.marks);



&#x20;   return 0;

}

