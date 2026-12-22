## Ex12 Add Elements from an Array into a TreeSet
## DATE:22-12-2026
## AIM:
To write a Java program that adds elements from an array into a TreeSet and displays the elements in sorted order.

## Algorithm:

1.Start and create an integer array.

2.Create an empty TreeSet.

3.Traverse the array using a loop.

4.Insert each array element into the TreeSet.

5.Display the TreeSet (elements appear in sorted order automatically).

## Program:

```
/*
Program that adds elements from an array into a TreeSet and displays the elements in sorted order.
Name: Karthik padmanaban R
Reg No: 212224110029
*/
import java.util.*;

public class ArrayToTreeSet {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        // Take array size from user
        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        // Input array elements
        System.out.println("Enter " + n + " integers:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        // Create a TreeSet
        TreeSet<Integer> set = new TreeSet<>();

        // Add array elements to TreeSet
        for (int num : arr) {
            set.add(num);
        }

        // Display sorted elements
        System.out.println("Elements in sorted order (TreeSet): " + set);

        sc.close();
    }
}
```

## Output:

<img width="620" height="280" alt="image" src="https://github.com/user-attachments/assets/5dadc347-a6b4-45f9-ab32-b40c6f16dcdf" />

## Result:
The program successfully adds elements from an array into a TreeSet.
