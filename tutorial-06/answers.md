# Question 1
## (a) Define a static method that returns the maximum number from 3 integer parameters.
```java
static int max(int a, int b, int c){
    int max = a;

    if(b > max){
        max = b;
    }

    if(c > max){
        max = c;
    }

    return max;
}

int highest = max(4, 9, 7);
```

## (b) Define a static method that that determine whether the given integer is a square number.
```java
static boolean squareNum(int num){
    if(num < 0){
        return false;
    }

    double root = Math.sqrt(num);
    return root * root == num;
}

boolean isSquare = squareNum(49);
```

## (c) Define a static method that use to compute combination function C(n,k). C(n,k) gives the number of different k-element subsets that can be found in a given set of n elements. C(n,k) = n! / (k! (n-k)!)
```java
static int combination(int n, int k){
    return factorial(n) / (factorial(k) * factorial(n-k));
}

static int factorial(int a){
    int factorial = 1;
    for(int i = a; i > 0; i--){
        factorial *= i;
    }
    return factorial;
}

System.out.println(combination(5,2));
```

## (d) Define a static method that used to determine whether the parameter is a pentagonal number. A pentagonal number is a figurate number that extends the concept of triangular and square numbers to the pentagon. Pn = ½ n(3n -1)
```java
static boolean isPentagonal(int num){
    if(num < 1){
        return false;
    }

    for(int i = 1; ; i++){
        int pentagonal = i * (3 * i - 1) / 2;

        if(pentagonal == num){
            return true;
        }

        if(pentagonal > num){
            return false;
        }
    }
}

System.out.println(isPentagonal(35));
```

## (e) Define a static method that displays the number of letters and the number of digits of a String parameter
```java
static void count(String a){
    String lowercase = a.toLowerCase();
    int letter = 0;
    int digit = 0;

    for(int i = 0; i < a.length(); i++){
        char ch = lowercase.charAt(i);

        if(ch >= 'a' && ch <= 'z'){
            letter++;
        }else if(ch >= '0' && ch <= '9'){
            digit++;
        }
    }
    System.out.println("Letters: " + letter + ", Digits: " + digit);
}
```

## (f) Define a static void method that generates 10 random numbers within 0 to 100 to the method’s parameter. The random numbers can be accessed by the main method.
```java
static void randomNum(int[] a){
    for(int i = 0; i < a.length; i++){
        a[i] = r.nextInt(101);
    }
}

int[] num = new int[10];
randomNum(num);
```

## (g) Define a static void method that returns the area and the circumference of a circle given the argument is radius. Area = πr2 and Circumference = 2 πr.
```java
static void circle(int r){
    double area, circumference;
    area = Math.PI * r * r;
    circumference = 2 * Math.PI * r;
    System.out.printf("Area: %.2f, Circumference: %.2f", area, circumference);
}
```

## (h) Define a static method that generate random number within 0 – 10. The method will return the first random number that generate twice. 
```java
static int randomNum(){
    boolean[] seen = new boolean[11];
    while(true){
        int num = r.nextInt(11);
        if(seen[num]){
            return num;
        }
        seen[num] = true;
    }
}
```

# Question 2
## Write a program that consists of a method that can display three numbers in decreasing order.
```java
static void descending(int[] a){
    for(int i = 0; i < a.length-1; i++){
        for(int j = 0; j < a.length-1-i; j++){
            if(a[j] < a[j+1]){
                int hold = a[j];
                 a[j] = a[j+1];
                a[j+1] = hold;
            }
        }
    }
    for(int i = 0; i < a.length; i++){
        System.out.print(a[i] + " ");
    }
}
```