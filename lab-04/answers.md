## Q1
```java
import java.util.Scanner;

public class Q1 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter an Integer: ");
        int n = input.nextInt();

        System.out.print("The factors are: ");
        for (int i = 1; i <= n; i++) {
            if (n % i == 0) {
                System.out.print(i);
                if (i != n) System.out.print(", ");
            }
        }
        System.out.println();
    }
}
```

## Q2
```java
import java.util.Scanner;

public class Q2 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter n: ");
        int n = input.nextInt();

        int total = 0;
        int term = 0;
        for (int i = 1; i <= n; i++) {
            term += i;        // 1, 1+2, 1+2+3, ...
            total += term;
        }
        System.out.println("Sum of the series: " + total);
    }
}
```

## Q3
```java
import java.util.Scanner;

public class Q3 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        double sum = 0, sumSq = 0;
        double min = Double.MAX_VALUE, max = -Double.MAX_VALUE;
        int count = 0;

        while (true) {
            System.out.print("Enter a score [negative score to quit]:");
            double score = input.nextDouble();
            if (score < 0) break;

            sum += score;
            sumSq += score * score;
            if (score < min) min = score;
            if (score > max) max = score;
            count++;
        }

        if (count > 1) {
            double avg = sum / count;
            double s = Math.sqrt((sumSq - sum * sum / count) / (count - 1));
            System.out.printf("Minimum Score: %.0f%n", min);
            System.out.printf("Maximum Score: %.0f%n", max);
            System.out.printf("Average Score: %.2f%n", avg);
            System.out.printf("Standard Deviation: %.2f%n", s);
        } else {
            System.out.println("Need at least 2 scores.");
        }
    }
}
```
## Q4
```java
import java.util.Scanner;

public class Q4 {
    public static void printMonth(String name, int year, int startDay, int numDays) {
        System.out.println("\n     " + name + " " + year);
        System.out.println("Sun Mon Tue Wed Thu Fri Sat");

        for (int i = 0; i < startDay; i++)
            System.out.print("    ");

        for (int d = 1; d <= numDays; d++) {
            System.out.printf("%3d ", d);
            if ((startDay + d) % 7 == 0)
                System.out.println();
        }
        System.out.println();
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter the year: ");
        int year = input.nextInt();
        System.out.print("Enter the first day of the year (0=Sun, 1=Mon, ..., 6=Sat): ");
        int firstDay = input.nextInt();

        boolean leap = (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
        int[] days = {31, leap ? 29 : 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

        // hari pertama bulan Mei (index 4) dan Agustus (index 7)
        int offset = 0;
        for (int m = 0; m < 4; m++) offset += days[m];
        int mayStart = (firstDay + offset) % 7;

        for (int m = 4; m < 7; m++) offset += days[m];
        int augStart = (firstDay + offset) % 7;

        printMonth("May", year, mayStart, days[4]);
        printMonth("August", year, augStart, days[7]);
    }
}
```
## Q5
```java
import java.util.Random;

public class Q5 {
    public static void main(String[] args) {
        Random rand = new Random();
        int[] score = new int[2];
        int player = 0;
        boolean won = false;

        while (!won) {
            int roll;
            do {
                roll = rand.nextInt(6) + 1;
                score[player] += roll;
                System.out.println("Player " + (player + 1) + " rolls " + roll
                        + " (total: " + score[player] + ")");

                if (score[player] > 100) {
                    won = true;
                    break;
                }
            } while (roll == 6);        // dapat 6 -> lempar lagi

            if (!won) player = 1 - player;   // ganti giliran
        }

        System.out.println("Player " + (player + 1) + " wins!");
    }
}
```
## Q6

```java

