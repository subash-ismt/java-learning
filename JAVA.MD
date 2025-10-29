# Java Learning Guide

## 1. Java Basics — Syntax, Core Concepts & Examples

### Introduction to Java

* Java is an object-oriented, platform-independent, and secure programming language.
* Runs on the JVM (Java Virtual Machine).
* File extension: `.java`

### Java Structure

```java
public class MyFirstProgram {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### Variables and Data Types

```java
int age = 25;
double price = 19.99;
char grade = 'A';
boolean isJavaFun = true;
String name = "Nuiyoon";
```

### Type Casting

```java
int num = 10;
double decimal = num; // implicit casting

double val = 9.78;
int intVal = (int) val; // explicit casting
```

### Operators

* Arithmetic: `+ - * / %`
* Assignment: `= += -=`
* Comparison: `== != > < >= <=`
* Logical: `&& || !`
* Increment/Decrement: `++ --`

```java
int x = 10;
System.out.println(x + 5); // 15
```

### Control Statements

**If-Else**

```java
int num = 5;
if (num > 0)
    System.out.println("Positive");
else
    System.out.println("Negative");
```

**Switch**

```java
int day = 3;
switch(day) {
    case 1: System.out.println("Monday"); break;
    case 2: System.out.println("Tuesday"); break;
    default: System.out.println("Other Day");
}
```

**Loops**

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

int j = 0;
while (j < 5) {
    System.out.println(j);
    j++;
}
```

### Arrays

```java
int[] numbers = {1, 2, 3, 4, 5};
System.out.println(numbers[0]); // 1

for (int num : numbers) {
    System.out.println(num);
}
```

### Methods

```java
public class Calculator {
    static int add(int a, int b) {
        return a + b;
    }
    public static void main(String[] args) {
        System.out.println(add(5, 3)); // 8
    }
}
```

### Classes and Objects

```java
class Car {
    String color;
    int year;
    void start() {
        System.out.println("Car started");
    }
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Car();
        myCar.color = "Red";
        myCar.year = 2022;
        myCar.start();
    }
}
```

## 2. OOP Concepts in Java

### 1. Encapsulation

```java
class Account {
    private double balance;

    public void deposit(double amount) {
        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

### 2. Inheritance

```java
class Animal {
    void eat() {
        System.out.println("Eating...");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking...");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.bark();
    }
}
```

### 3. Polymorphism

**Method Overloading**

```java
class MathOps {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
}
```

**Method Overriding**

```java
class Animal {
    void sound() { System.out.println("Animal sound"); }
}

class Cat extends Animal {
    void sound() { System.out.println("Meow"); }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Cat();
        a.sound(); // Meow
    }
}
```

### 4. Abstraction

**Abstract Class**

```java
abstract class Vehicle {
    abstract void start();
}

class Bike extends Vehicle {
    void start() {
        System.out.println("Bike starts with key");
    }
}
```

**Interface**

```java
interface MusicPlayer {
    void play();
}

class Phone implements MusicPlayer {
    public void play() {
        System.out.println("Playing music");
    }
}
```

### Access Modifiers Summary

| Modifier  | Same Class | Same Package | Subclass | Other Packages |
| --------- | ---------- | ------------ | -------- | -------------- |
| private   | ✅          | ❌            | ❌        | ❌              |
| default   | ✅          | ✅            | ❌        | ❌              |
| protected | ✅          | ✅            | ✅        | ❌              |
| public    | ✅          | ✅            | ✅        | ✅              |

### Additional Core Topics

* Constructors
* Static Keyword
* this & super
* final Keyword
* Packages
* Exception Handling
* Collections Framework
* Streams and Lambdas (Java 8+)
