## Q1
```java
import java.util.Scanner;

public class Q1 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter temperature in Fahrenheit: ");
        double f = input.nextDouble();
        double c = (f - 32) / 1.8;
        System.out.printf("Celsius: %.2f%n", c);
    }
}
```

## Q2
```java
import java.util.Scanner;

public class Q2 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter price of the car (P): ");
        double p = input.nextDouble();
        System.out.print("Enter down payment (D): ");
        double d = input.nextDouble();
        System.out.print("Enter interest rate in % (R): ");
        double r = input.nextDouble();
        System.out.print("Enter loan duration in year (Y): ");
        double y = input.nextDouble();

        double m = (p - d) * (1 + r * y / 100) / (y * 12);
        System.out.printf("Monthly payment: %.2f%n", m);
    }
}
```

## Q3
```java
import java.util.Random;

public class Q3 {
    public static void main(String[] args) {
        Random rand = new Random();
        int a = rand.nextInt(41) + 10;   // 10 - 50
        int b = rand.nextInt(41) + 10;
        int c = rand.nextInt(41) + 10;

        int sum = a + b + c;
        double avg = sum / 3.0;

        System.out.println("Numbers: " + a + ", " + b + ", " + c);
        System.out.println("Sum: " + sum);
        System.out.printf("Average: %.2f%n", avg);
    }
}
```
## Q4

```java
import java.util.Scanner;

public class Q4 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter the number of seconds: ");
        int total = input.nextInt();

        int hours = total / 3600;
        int minutes = (total % 3600) / 60;
        int seconds = total % 60;

        System.out.println(total + " seconds is " + hours + " hours, "
                + minutes + " minutes and " + seconds + " seconds");
    }
}
```

## Q5

```java
import java.util.Random;

public class Q5 {
    public static void main(String[] args) {
        Random rand = new Random();
        int num = rand.nextInt(10001);   // 0 - 10000

        int temp = num;
        int sum = 0;
        while (temp > 0) {
            sum += temp % 10;
            temp /= 10;
        }

        System.out.println("Number: " + num);
        System.out.println("Sum of digits: " + sum);
    }
}
```

## Q6

```java
import java.util.Scanner;

public class Q6 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter the amount of water in gram: ");
        double gram = input.nextDouble();
        System.out.print("Enter the initial temperature in Fahrenheit: ");
        double fInitial = input.nextDouble();
        System.out.print("Enter the final temperature in Fahrenheit: ");
        double fFinal = input.nextDouble();

        double m = gram / 1000;                       // gram -> kg
        double cInitial = (fInitial - 32) / 1.8;      // F -> C
        double cFinal = (fFinal - 32) / 1.8;

        double q = m * (cFinal - cInitial) * 4184;
        System.out.printf("The energy needed is %e%n", q);
    }
}
```
