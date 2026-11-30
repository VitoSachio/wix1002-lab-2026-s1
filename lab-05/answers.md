## Q1
```java
import java.util.Random;
import java.util.Scanner;

public class Q1 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        Random rand = new Random();

        System.out.print("Enter number of students: ");
        int n = input.nextInt();
        int[] scores = new int[n];

        int sum = 0;
        int max = 0;
        int min = 100;

        System.out.println("List of scores:");
        for (int i = 0; i < n; i++) {
            scores[i] = rand.nextInt(101);
            System.out.println("Student " + (i + 1) + ": " + scores[i]);
            sum += scores[i];
            if (scores[i] > max) max = scores[i];
            if (scores[i] < min) min = scores[i];
        }

        double avg = (double) sum / n;
        System.out.println("Highest score: " + max);
        System.out.println("Lowest score: " + min);
        System.out.printf("Average score: %.2f%n", avg);
    }
}
```
## Q2
```java
import java.util.Random;

public class Q2 {
    public static void main(String[] args) {
        Random rand = new Random();
        int[] numbers = new int[10];
        int count = 0;

        while (count < 10) {
            int num = rand.nextInt(21);
            boolean duplicate = false;

            for (int i = 0; i < count; i++) {
                if (numbers[i] == num) {
                    duplicate = true;
                    break;
                }
            }

            if (!duplicate) {
                numbers[count] = num;
                count++;
            }
        }

        for (int i = 0; i < numbers.length; i++)
            System.out.print(numbers[i] + " ");
        System.out.println();
    }
}
```
## Q3
```java
import java.util.Random;
import java.util.Scanner;

public class Q3 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        Random rand = new Random();

        System.out.print("Enter number of employees: ");
        int n = input.nextInt();
        int[][] hours = new int[n][7];

        System.out.println("Employee  Day1 Day2 Day3 Day4 Day5 Day6 Day7  Total");
        for (int i = 0; i < n; i++) {
            int total = 0;
            System.out.printf("%-10d", i + 1);
            for (int j = 0; j < 7; j++) {
                hours[i][j] = rand.nextInt(8) + 1;
                total += hours[i][j];
                System.out.printf("%-5d", hours[i][j]);
            }
            System.out.printf(" %d%n", total);
        }
    }
}
```
## Q4
```java
public class Q4 {
    public static void main(String[] args) {
        int[][] matrix = {{1, 5, 7},
                          {3, 6, 9},
                          {5, 3, 8}};
        int[][] rotated = new int[3][3];

        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                rotated[j][2 - i] = matrix[i][j];
            }
        }

        System.out.println("3 by 3 Matrix");
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++)
                System.out.print(matrix[i][j] + " ");
            System.out.println();
        }

        System.out.println("After rotates 90 degrees clockwise");
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++)
                System.out.print(rotated[i][j] + " ");
            System.out.println();
        }
    }
}
```
## Q5
```java
import java.util.Random;
import java.util.Scanner;

public class Q5 {
    public static void main(String[] args) {
        Random rand = new Random();
        Scanner input = new Scanner(System.in);
        int[] arr = new int[20];

        System.out.println("A list of 20 random integer within 0 to 100");
        for (int i = 0; i < arr.length; i++) {
            arr[i] = rand.nextInt(101);
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        for (int i = 0; i < arr.length - 1; i++) {
            for (int j = 0; j < arr.length - 1 - i; j++) {
                if (arr[j] < arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        System.out.println("Array in descending order");
        for (int i = 0; i < arr.length; i++)
            System.out.print(arr[i] + " ");
        System.out.println();

        System.out.print("Enter a number to search: ");
        int target = input.nextInt();

        int linearLoops = 0;
        boolean linearFound = false;
        for (int i = 0; i < arr.length; i++) {
            linearLoops++;
            if (arr[i] == target) {
                linearFound = true;
                break;
            }
        }
        System.out.println(target + (linearFound ? " found" : " not found"));
        System.out.println("Linear Search - " + linearLoops + " loop(s)");

        int low = 0;
        int high = arr.length - 1;
        int binaryLoops = 0;
        boolean binaryFound = false;
        while (low <= high) {
            binaryLoops++;
            int mid = (low + high) / 2;
            if (arr[mid] == target) {
                binaryFound = true;
                break;
            } else if (arr[mid] < target) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        System.out.println(target + (binaryFound ? " found" : " not found"));
        System.out.println("Binary Search - " + binaryLoops + " loop(s)");
    }
}
```
## Q6
```java
import java.util.Scanner;

public class Q6 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter the number of row of Pascal Triangle to generate: ");
        int n = input.nextInt();

        int[][] pascal = new int[n][n];

        for (int i = 0; i < n; i++) {
            pascal[i][0] = 1;
            for (int j = 1; j <= i; j++) {
                pascal[i][j] = pascal[i - 1][j - 1] + pascal[i - 1][j];
            }
        }

        System.out.println("The Pascal Triangle with " + n + " row(s)");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++)
                System.out.printf("%-4d", pascal[i][j]);
            System.out.println();
        }
    }
}
```
