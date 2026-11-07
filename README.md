Print Name,Age,College
#include <stdio.h>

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

Q20:- Write a C Program to check given number is an Armstrong or not 
<img width="1917" height="1198" alt="Q20" src="https://github.com/user-attachments/assets/3e6d2c28-065b-40b4-818d-29a2b436fa3f" />

Q19: - Write a C Program to check whether a number is palindrome or not
<img width="1902" height="1197" alt="Q19" src="https://github.com/user-attachments/assets/750ebd3c-df20-4380-822e-9391dfa0b476" />

Q18: - Write a C Program to calculate sum of natural numbers
<img width="1917" height="1198" alt="Q18" src="https://github.com/user-attachments/assets/c1e82ce3-a7b4-4154-94e5-89ff7d27669d" />

Q17: - Write a C Program to find the LCM
<img width="1917" height="1198" alt="Q17" src="https://github.com/user-attachments/assets/d1bf6200-c6da-44e1-be34-5310c1e984f6" />

Q16: - Write a C Program to find the GCD
<img width="1917" height="1198" alt="Q16" src="https://github.com/user-attachments/assets/4460ff0f-416b-456c-94a3-2b1fcbfa74fc" />

Q15: - Write a C Program to display Fibonacci Series
<img width="1885" height="1198" alt="Q15" src="https://github.com/user-attachments/assets/8b9fe245-eeff-486f-9f2c-3406d00a28d6" />

Q14: - Write a C Program to find factorial of given number
<img width="1917" height="1198" alt="Q14" src="https://github.com/user-attachments/assets/faaf9168-6630-4e6a-9865-b982054446ab" />

Q13:- Write a C Program to swap two numbers using third number
<img width="1917" height="1198" alt="Q13" src="https://github.com/user-attachments/assets/32750967-f98d-4cbe-8993-3c80b9517715" />

Q12:- Write a C Program to swap two numbers without using third number
<img width="1917" height="1198" alt="Q12" src="https://github.com/user-attachments/assets/04c11621-8513-4cd7-a7ab-12a05c128209" />

Q11:- Write a C Program to check whether a character is an alphabet or not
<img width="1917" height="1198" alt="Q11" src="https://github.com/user-attachments/assets/ad18e310-bcb8-4ed3-83e1-64c49356f147" />

Q10:- Write a C Program to calculate area and perimeter of rectangle
<img width="1917" height="1198" alt="Q10" src="https://github.com/user-attachments/assets/5142a39b-2b78-4cb0-9774-b713269039c0" />

Q9:- Write a C Program to calculate Fahrenheit to celsius 
<img width="1915" height="1198" alt="Q9" src="https://github.com/user-attachments/assets/86b317fe-5655-45a1-94cf-539433169958" />

Q8:- Write a C Program to find the largest number among three numbers
<img width="1916" height="1198" alt="Q8" src="https://github.com/user-attachments/assets/822ddd8e-75db-4f87-8663-50a2ccc00561" />

Q7:- Write a C Program to check whether a number is even or odd using ternary operators
<img width="1912" height="1193" alt="Q7" src="https://github.com/user-attachments/assets/d4abd029-1549-4e45-b187-55e88029a658" />

Q6:- Write a C Program to compute quotient and remainder
<img width="1916" height="1137" alt="Q6" src="https://github.com/user-attachments/assets/720de222-5acb-49f6-a315-0219b093c60a" />

Q5:- Write a C Program to check whether a number is positive or negative or zero
<img width="1917" height="1135" alt="Q5" src="https://github.com/user-attachments/assets/52f3bf34-d04f-42ca-a315-590c38f8d6e0" />

Q4:- Write a C Program to find size of int,float,char,double
<img width="1455" height="1181" alt="Q4" src="https://github.com/user-attachments/assets/79ea9031-4b7c-447c-b6a4-19bfae9d4128" />

Q3:- Write a C Program that accepts the salary and age from the user and displays the same as the output on the screen
<img width="1917" height="1120" alt="Q3" src="https://github.com/user-attachments/assets/50faeb65-29f7-48ec-ac18-4754a69da242" />

Q2:- Write a program that prints the ASCII values of the characters 'H' and 'f'
<img width="1628" height="1147" alt="Q2" src="https://github.com/user-attachments/assets/6ad9b2e9-d018-4606-89b6-2ccffa2c8d62" />

Q1:- Write a program to add two numbers that accept numbers from the user console
<img width="1901" height="1198" alt="Q1" src="https://github.com/user-attachments/assets/d2f0ff74-8043-4b07-9879-ad5972fd2667" />
