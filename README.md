# Indexing a Java string

[Piyush Upadhyay](https://github.com/piyushu69) · Java · Coursework

This exercise lines up each character with its zero-based position. Save the snippet as `AssignmentTask.java`, compile it with `javac AssignmentTask.java` and run `java AssignmentTask`. Enter `code` when the program waits for input.

```text
index:  0   1   2   3
chars:  c   o   d   e
```

The two loops use the same index range. Java’s `charAt` reads UTF-16 code units, so an emoji may occupy more than one position.

```java
import java.util.Scanner;

public class AssignmentTask {
    public static void main(String[] args) {
        try (Scanner scan = new Scanner(System.in)) {
            String input = scan.nextLine();
            System.out.print("index:");
            for (int i = 0; i < input.length(); i++) {
                System.out.print("\t" + i);
            }
            System.out.print("\nchars:");
            for (int i = 0; i < input.length(); i++) {
                System.out.print("\t" + input.charAt(i));
            }
            System.out.println();
        }
    }
}
```
