# 1. Write statements for each of the following
## a. Store ten random integers within 0 to 1000 to a text file name integer.txt.
```java
Random generator = new Random();

try{
    PrintWriter outputStream = new PrintWriter(new FileOutputStream("integer.txt"));
    for(int i = 0; i< 10; i++){
        outputStream.println(generator.nextInt(1001));
    }
    outputStream.close();
} catch (IOException e){
    System.out.println("Problem with file output");
}
```

## b. Read from the text file generated in a. Display all the integer and the largest integer. 
```java
try{
    Scanner inputStream = new Scanner(new FileInputStream("integer.txt"));
    int largest = 0;

    while(inputStream.hasNextInt()){
        int value = inputStream.nextInt();
        System.out.print(value + " ");
        if(value > largest){
            largest = value;
        }
    }

    inputStream.close();
    System.out.println();
    System.out.println("Largest: " + largest);
} catch (FileNotFoundException e){
    System.out.println("integer.txt was nor found.");
} catch (IOException e){
    System.out.println("Problem with file output");
}
```

## c. Store ten random integers within 0 to 1000 to a binary file name integer.dat.
```java
Random generator = new Random();

try{
    ObjectOutputStream outputStream = new ObjectOutputStream(new FileOutputStream("integer.dat"));

    for(int i = 0; i < 10; i++){
        outputStream.writeInt(generator.nextInt(1001));
    }

    outputStream.close();
} catch (IOException e){
    System.out.println("Problem with file output");
}
```

## d. Read from the binary file generated in a c. Display the all the integer and the average.
```java
try{
    ObjectInputStream inputStream = new ObjectInputStream(new FileInputStream("integer.dat"));
    int sum = 0;
    int count = 0;

    try{
        while(true){
            int value = inputStream.readInt();
            System.out.print(value + " ");
            sum += value;
            count++;
            }
    } catch (EOFException e){

    }
    inputStream.close();
    System.out.println();
    System.out.printf("Average: %.2f%n", (double)sum/count);
} catch (FileNotFoundException e){
    System.out.println("integer.dat was not found.");
} catch (IOException e){
    System.out.println("Problem with file output");
}
```

# 2. Correct the error for the following statements
## a
```java
PrintWriter out = new PrintWriter(new FileOutputStream("d:\\data\\matrix.txt"));
```

## b
```java
try {
    PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
    out.close();
} catch (FileNotFoundException e) {
    System.out.println("Problem with file output");
}
```

## c
```java
int num;
try{
    ObjectInputStream a = new ObjectInputStream(new FileInputStream("data.dat"));
    num = a.readInt();
    a.close();
} catch (FileNotFoundException e){
    System.out.println("data.dat was not found");
} catch (IOException e){
    System.out.println("Problem with file input");
}
```

## d
```java
try{
    ObjectOutputStream o = new ObjectOutputStream (new FileOutputStream("data.dat"));
    o.writeChar('A');
    o.close();
} catch (IOException e){
    System.out.println("Problem with file output");
}
```

# 3. Write a program that convert a sentence into binary number (ASCII code 8 bit) and store it in a text file named data.txt. Then, read from the text file and display the sentence.
```java
import java.util.Scanner;
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.io.FileNotFoundException;

public class BinaryNumberConverter{
   public static void main(String[] args){
      Scanner sc = new Scanner(System.in);
      
      System.out.print("Enter a sentence: ");
      String sentence = sc.nextLine();
      
      int group = 0;
      
      try{
         
         PrintWriter outputStream = new PrintWriter(new FileOutputStream("data.txt"));
         
         for(int i = 0; i < sentence.length(); i++){
            char character = sentence.charAt(i);
            int ch = (int)character;
            String binary = "";
            
            for(int j = 0; j < 8; j++){
               int remainder = ch % 2;
               ch = ch / 2;
               binary = remainder + binary;
            }
            outputStream.println(binary);
            group++;
          }
          
          outputStream.close();
          System.out.println("data.txt holds " + group + " groups of 8 bits.");
       } catch (IOException e){
         System.out.println("Problem with file output");
       }
       
       
       try{
         BufferedReader inputStream = new BufferedReader(new FileReader("data.txt"));
         
         String binary;
         String result = "";
         
         while((binary = inputStream.readLine()) != null){
            int decimal = Integer.parseInt(binary,2);
            char character = (char)decimal;
            
            result = result + character;
         }
         inputStream.close();
         System.out.print("Sentence: " + result);
       } catch (FileNotFoundException e){
         System.out.println("data.txt was not found");
       } catch (IOException e){
         System.out.println("Problem with file output");
       }
   }
}
```
