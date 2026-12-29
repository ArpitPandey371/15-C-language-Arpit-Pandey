## 📚 TABLE OF CONTENTS

- [Assignment I – Section A](#assignment-i-section-a)
- [Assignment II – Section A](#assignment-ii-section-a)💻 C Programming Lab – DAVV IIPS
📚 TABLE OF CONTENTS

- "🟢 Assignment I – Section A" (#assignment-i--section-a)
- "🔵 Assignment II – Section A" (#assignment-ii--section-a)


int main() {
    printf("Name: Arpit Pandey\n");
    printf("Age: 18\n");
    printf("College: IIPS, DAVV\n");

    return 0;
}

Input Display and Name
#include <stdio.h>

int main() {
    char name[50];

    printf("Enter your name: ");
    scanf("%s", name);

    printf("Your name is: %s\n", name);

    return 0;
}

Input your age and Display it
#include <stdio.h>

int main() {
    int age;

    printf("Enter your age: ");
    scanf("%d", &age);

    printf("Your age is: %d\n", age);

    return 0;
}

Input your roll number and display it
#include <stdio.h>

int main() {
    int rollNo;

    printf("Enter your roll number: ");
    scanf("%d", &rollNo);

    printf("Your roll number is: %d\n", rollNo);

    return 0;
}

Input marks of a student and display the marks
#include <stdio.h>

int main() {
    float marks;

    printf("Enter your marks: ");
    scanf("%f", &marks);

    printf("Your marks are: %.2f\n", marks);

    return 0;
}


#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("First integer: %d\n", a);
    printf("Second integer: %d\n", b);

    return 0;
}

#include <stdio.h>

int main() {
    int a, b, c;

    printf("Enter three integers: ");
    scanf("%d %d %d", &a, &b, &c);

    printf("First integer: %d\n", a);
    printf("Second integer: %d\n", b);
    printf("Third integer: %d\n", c);

    return 0;
}

#include <stdio.h>

int main() {
    char name[50];
    int rollNo;
    float marks;

    printf("Enter your name: ");
    scanf("%s", name);

    printf("Enter your roll number: ");
    scanf("%d", &rollNo);

    printf("Enter your marks: ");
    scanf("%f", &marks);

    printf("\nStudent Details\n");
    printf("Name: %s\n", name);
    printf("Roll Number: %d\n", rollNo);
    printf("Marks: %.2f\n", marks);

    return 0;
}

#include <stdio.h>

int main() {
    float a, b;

    printf("Enter two floating-point numbers: ");
    scanf("%f %f", &a, &b);

    printf("First number: %.2f\n", a);
    printf("Second number: %.2f\n", b);

    return 0;
}

#include <stdio.h>

int main() {
    float length, breadth;

    printf("Enter length: ");
    scanf("%f", &length);

    printf("Enter breadth: ");
    scanf("%f", &breadth);

    printf("Length = %.2f\n", length);
    printf("Breadth = %.2f\n", breadth);

    return 0;
}

#include <stdio.h>

int main() {
    int a, b, sum;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    sum = a + b;

    printf("Sum = %d\n", sum);

    return 0;
}

#include <stdio.h>

int main() {
    int a, b, difference;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    difference = a - b;

    printf("Difference = %d\n", difference);

    return 0;
}

#include <stdio.h>

int main() {
    int a, b, product;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    product = a * b;

    printf("Product = %d\n", product);

    return 0;
}

#include <stdio.h>

int main() {
    float a, b, quotient;

    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);

    if (b != 0) {
        quotient = a / b;
        printf("Quotient = %.2f\n", quotient);
    } else {
        printf("Division by zero is not possible.\n");
    }

    return 0;
}

#include <stdio.h>

int main() {
    int a, b, remainder;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    if (b != 0) {
        remainder = a % b;
        printf("Remainder = %d\n", remainder);
    } else {
        printf("Division by zero is not possible.\n");
    }

    return 0;
}

#include <stdio.h>

int main() {
    float a, b;

    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);

    printf("Addition = %.2f\n", a + b);
    printf("Subtraction = %.2f\n", a - b);
    printf("Multiplication = %.2f\n", a * b);

    if (b != 0) {
        printf("Division = %.2f\n", a / b);
    } else {
        printf("Division by zero is not possible.\n");
    }

    return 0;
}

#include <stdio.h>

int main() {
    float length, breadth, area;

    printf("Enter length: ");
    scanf("%f", &length);

    printf("Enter breadth: ");
    scanf("%f", &breadth);

    area = length * breadth;

    printf("Area of rectangle = %.2f\n", area);

    return 0;
}

#include <stdio.h>

int main() {
    float length, breadth, perimeter;

    printf("Enter length: ");
    scanf("%f", &length);

    printf("Enter breadth: ");
    scanf("%f", &breadth);

    perimeter = 2 * (length + breadth);

    printf("Perimeter of rectangle = %.2f\n", perimeter);

    return 0;
}

#include <stdio.h>

int main() {
    float side, area;

    printf("Enter side of square: ");
    scanf("%f", &side);

    area = side * side;

    printf("Area of square = %.2f\n", area);

    return 0;
}

#include <stdio.h>

int main() {
    float a, b, c, average;

    printf("Enter three numbers: ");
    scanf("%f %f %f", &a, &b, &c);

    average = (a + b + c) / 3;

    printf("Average = %.2f\n", average);

    return 0;
}

# Assignment I – Section A
# 🟢 Assignment I – Section A
Q1:- Write a program to add two numbers that accept numbers from the user console
<img width="1901" height="1198" alt="Q1" src="https://github.com/user-attachments/assets/d2f0ff74-8043-4b07-9879-ad5972fd2667" />

Q2:- Write a program that prints the ASCII values of the characters 'H' and 'f'
<img width="1628" height="1147" alt="Q2" src="https://github.com/user-attachments/assets/6ad9b2e9-d018-4606-89b6-2ccffa2c8d62" />

Q3:- Write a C Program that accepts the salary and age from the user and displays the same as the output on the screen
<img width="1917" height="1120" alt="Q3" src="https://github.com/user-attachments/assets/50faeb65-29f7-48ec-ac18-4754a69da242" />

Q4:- Write a C Program to find size of int,float,char,double
<img width="1455" height="1181" alt="Q4" src="https://github.com/user-attachments/assets/79ea9031-4b7c-447c-b6a4-19bfae9d4128" />

Q5:- Write a C Program to check whether a number is positive or negative or zero
<img width="1917" height="1135" alt="Q5" src="https://github.com/user-attachments/assets/52f3bf34-d04f-42ca-a315-590c38f8d6e0" />

Q6:- Write a C Program to compute quotient and remainder
<img width="1916" height="1137" alt="Q6" src="https://github.com/user-attachments/assets/720de222-5acb-49f6-a315-0219b093c60a" />

Q7:- Write a C Program to check whether a number is even or odd using ternary operators
<img width="1912" height="1193" alt="Q7" src="https://github.com/user-attachments/assets/d4abd029-1549-4e45-b187-55e88029a658" />

Q8:- Write a C Program to find the largest number among three numbers
<img width="1916" height="1198" alt="Q8" src="https://github.com/user-attachments/assets/822ddd8e-75db-4f87-8663-50a2ccc00561" />

Q9:- Write a C Program to calculate Fahrenheit to celsius 
<img width="1915" height="1198" alt="Q9" src="https://github.com/user-attachments/assets/86b317fe-5655-45a1-94cf-539433169958" />

Q10:- Write a C Program to calculate area and perimeter of rectangle
<img width="1917" height="1198" alt="Q10" src="https://github.com/user-attachments/assets/5142a39b-2b78-4cb0-9774-b713269039c0" />

Q11:- Write a C Program to check whether a character is an alphabet or not
<img width="1917" height="1198" alt="Q11" src="https://github.com/user-attachments/assets/ad18e310-bcb8-4ed3-83e1-64c49356f147" />

Q12:- Write a C Program to swap two numbers without using third number
<img width="1917" height="1198" alt="Q12" src="https://github.com/user-attachments/assets/04c11621-8513-4cd7-a7ab-12a05c128209" />

Q13:- Write a C Program to swap two numbers using third number
<img width="1917" height="1198" alt="Q13" src="https://github.com/user-attachments/assets/32750967-f98d-4cbe-8993-3c80b9517715" />

Q14: - Write a C Program to find factorial of given number
<img width="1917" height="1198" alt="Q14" src="https://github.com/user-attachments/assets/faaf9168-6630-4e6a-9865-b982054446ab" />

Q15: - Write a C Program to display Fibonacci Series
<img width="1885" height="1198" alt="Q15" src="https://github.com/user-attachments/assets/8b9fe245-eeff-486f-9f2c-3406d00a28d6" />

Q16: - Write a C Program to find the GCD
<img width="1917" height="1198" alt="Q16" src="https://github.com/user-attachments/assets/4460ff0f-416b-456c-94a3-2b1fcbfa74fc" />

Q17: - Write a C Program to find the LCM
<img width="1917" height="1198" alt="Q17" src="https://github.com/user-attachments/assets/d1bf6200-c6da-44e1-be34-5310c1e984f6" />

Q18: - Write a C Program to calculate sum of natural numbers
<img width="1917" height="1198" alt="Q18" src="https://github.com/user-attachments/assets/c1e82ce3-a7b4-4154-94e5-89ff7d27669d" />

Q19: - Write a C Program to check whether a number is palindrome or not
<img width="1902" height="1197" alt="Q19" src="https://github.com/user-attachments/assets/750ebd3c-df20-4380-822e-9391dfa0b476" />

Q20:- Write a C Program to check given number is an Armstrong or not 
<img width="1917" height="1198" alt="Q20" src="https://github.com/user-attachments/assets/3e6d2c28-065b-40b4-818d-29a2b436fa3f" />

# Assignment II – Section A

Q21:- Write a C program to check whether a given number is prime or not.
<img width="1917" height="1198" alt="Q21" src="https://github.com/user-attachments/assets/d9ac1b41-94f5-4383-bd86-50034cd4819b" />

Q22:- Write a C program to calculate the grade of a student based on marks using if-else-if statements.
<img width="1917" height="1198" alt="Q22" src="https://github.com/user-attachments/assets/f0e55c1e-1fa8-47d1-95fa-7f0c3e474dba" />

Q23:- Write a C program to create a simple calculator using switch-case for addition, subtraction, multiplication and division.
<img width="1917" height="1198" alt="Q 23" src="https://github.com/user-attachments/assets/0b4b2f4c-51a2-4856-b6fe-7f7e50bf3c7f" />

Q24:- Write a C program to print numbers from 1 to 50 using a loop, but skip the multiples of 5 using the continue statement.
<img width="1917" height="1197" alt="Q 24" src="https://github.com/user-attachments/assets/f2ff8634-6b3c-4fd3-9275-31d3440bc315" />

Q25:- Write a C program to print numbers from 1 to 100 and stop the loop when the number reaches 50 using the break statement.
<img width="1917" height="1138" alt="Q 25" src="https://github.com/user-attachments/assets/ec1a96ec-ae74-40bc-9b96-63c7881447b2" />

Q26:- Write a C program to find the largest and smallest elements in a one-dimensional array.
<img width="1917" height="1198" alt="Q 26" src="https://github.com/user-attachments/assets/3e10a9a0-09da-4f2f-b897-042f80e9c2b3" />

Q27:- Write a C program to find the length of a string and copy one string into another using standard string functions.
<img width="1915" height="1137" alt="Q 27" src="https://github.com/user-attachments/assets/4e1dba54-3b49-4faa-9489-14391ba67369" />

Q28:- Write a C program to concatenate two strings and compare two strings using standard string library functions.
<img width="1917" height="1198" alt="Q 28" src="https://github.com/user-attachments/assets/3c17ca22-07da-48b8-a164-bc62bf0a4275" />

Q29:- Write a C program to print the following pattern using nested loops.
<img width="1913" height="1193" alt="Q 29" src="https://github.com/user-attachments/assets/ef1a169e-d405-49e2-8dfe-3b7b5a351eb9" />

Q30:- Write a C program to print the following pattern using nested loops.
<img width="1917" height="1197" alt="Q 30" src="https://github.com/user-attachments/assets/0fd1ff58-9a99-4d9b-9fe6-39fe63aee125" />

Q31:- Write a C program to print the following pattern using nested loops.
<img width="1917" height="1198" alt="Q 31" src="https://github.com/user-attachments/assets/8041647f-fb33-40f2-acfc-03f73b6a8a37" />

Q32:- Write a C program to add two matrices using two-dimensional arrays.
<img width="1917" height="1198" alt="Q 32" src="https://github.com/user-attachments/assets/839f1f6e-cf08-4561-8fad-c94c1220c14d" />

Q33:- Write a C program using a function with arguments and a return value to calculate the sum of two numbers.
<img width="1917" height="1198" alt="Q 33" src="https://github.com/user-attachments/assets/0ab3dd4d-c545-4cb8-b4f3-0411ca5a483d" />

Q34:- Write a C program to demonstrate call by value and call by reference by swapping two numbers.
<img width="1917" height="1198" alt="Q 34" src="https://github.com/user-attachments/assets/0c3664ea-0ee6-48a9-8335-c5c52b1a2136" />

Q35:- Write a C program to find the factorial of a number using recursion.
<img width="1910" height="1198" alt="Q 35" src="https://github.com/user-attachments/assets/080d4747-cee0-4e72-bf12-f1a73451728c" />

Q36:- Write a C program to demonstrate the use of the exit() function with a suitable condition.
<img width="1917" height="1198" alt="Q 36" src="https://github.com/user-attachments/assets/366a2273-18c4-4074-b659-27ea6b6de5fd" />

Q37:- Write a C program to swap two numbers using pointers and display their values before and after swapping.
<img width="1917" height="1198" alt="Q 37" src="https://github.com/user-attachments/assets/5814539c-8f73-4d39-99a7-54caf6a1c47c" />

Q38:- Write a C program using a structure to store and display the details of a student, including name, roll number and marks.
<img width="1915" height="1198" alt="Q 38" src="https://github.com/user-attachments/assets/f5a27b41-1942-4435-b6c5-5a05cc2a76c9" />

Q39:- Write a C program using an array of structures to store the details of 5 employees and display the details of an employee based on a given condition.
<img width="1917" height="1198" alt="Q39" src="https://github.com/user-attachments/assets/afebfc92-d53e-4cd8-8207-31ff40de03d2" />

Q40:- Write a C program to demonstrate the use of a union and display its members.
<img width="1917" height="1198" alt="Q 40" src="https://github.com/user-attachments/assets/983eba47-e6bb-43e3-a6e8-04e014580f5c" />
