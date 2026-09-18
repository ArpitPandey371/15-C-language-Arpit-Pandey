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
