# Encapsulation in Java

Encapsulation is one of the main ideas in Object Oriented Programming (OOP).
It means keeping data and the methods that work on that data inside one class.

It also means we do not allow direct access to the data from outside the class.
Instead, we use methods to read or change the data.
This keeps the data safe and controlled.

In Java, encapsulation is usually done by:

* keeping variables private
* using public getter and setter methods

So only the class decides how data is used.

---

## Why encapsulation is useful

Encapsulation helps in many ways:

### 1. Data Hiding

Sensitive data cannot be accessed directly.

### 2. Modularity

Code becomes organized and easy to manage.

### 3. Security

Prevents wrong or unsafe changes.

### 4. Flexibility

Internal code can change later without breaking other code.

---

## Simple Example

```java
class Student {
    private String name;
    private int marks;

    public void setName(String n) {
        name = n;
    }

    public String getName() {
        return name;
    }

    public void setMarks(int m) {
        if (m >= 0 && m <= 100) {
            marks = m;
        } else {
            System.out.println("Invalid marks");
        }
    }

    public int getMarks() {
        return marks;
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.setName("Riya");
        s.setMarks(90);

        System.out.println(s.getName());
        System.out.println(s.getMarks());
    }
}
```

Here:

* variables are private
* only methods control the data

This prevents wrong values from being set.

---

## Explanation in simple terms

### Private variables

They cannot be accessed directly from outside.

### Getter methods

Used to read values.

### Setter methods

Used to update values safely.

### Data integrity

Only allowed operations can change data.

---

# Advantages of Encapsulation

## 1. Data Security

Important data stays protected.

```java
class Account {
    private double balance;

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
}
```

Balance cannot be changed directly.

---

## 2. Easy Maintenance

All logic stays in one place.

```java
class Wallet {
    private double money;

    public void update(double amount) {
        money += amount;
    }
}
```

If rules change, update only one method.

---

## 3. Flexibility

Internal details can change later.

```java
class Account {
    private double balance;

    public void withdraw(double amount) {
        double fee = 5;
        balance -= (amount + fee);
    }
}
```

Outside code stays the same.

---

## 4. Better Readability

Clear public methods show how to use the class.

---

# Disadvantages of Encapsulation

## 1. Extra Code

Getters and setters add more lines.

```java
class User {
    private String name;

    public void setName(String n) { name = n; }
    public String getName() { return name; }
}
```

It looks longer than direct access.

---

## 2. Harder for Beginners

Concepts like private and public may feel confusing at first.

But it becomes easier with practice.

---

# Conclusion

Encapsulation helps protect data and control how it is used.
It keeps code organized, safer, and easier to maintain.
Almost every real world Java program uses encapsulation.

Learning this concept is an important step in understanding OOP.

---

# TLDR (Summary)

* Encapsulation means keeping data and methods inside a class
* Data is private
* Access happens through methods
* Protects data
* Makes code cleaner and safer
* Needs more lines of code sometimes

---
