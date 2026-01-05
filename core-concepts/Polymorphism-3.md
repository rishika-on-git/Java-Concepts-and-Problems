# Polymorphism in Java

## 1. What is Polymorphism?

The word **polymorphism** means **many forms**.

In Java, it means:

> The same name can behave in different ways depending on the object or situation.

A simple real life idea:

* A teacher in school
* The same person is a parent at home
* The same person is a friend somewhere else 🙂

One person
Different roles
Different behavior
Same human

That is polymorphism.

---

## 2. Why do we need polymorphism?

It helps us write code that is:

✔ Clean
✔ Reusable
✔ Flexible

So instead of writing separate functions for everything, we can reuse the same name and let Java decide what to do.

---

## 3. Types of Polymorphism

Java has two main types:

1. Compile time polymorphism
2. Runtime polymorphism

Think of it like:

| Type         | When is the decision made?   |
| ------------ | ---------------------------- |
| Compile time | Before the program runs      |
| Runtime      | While the program is running |

---

# ⭐ Type 1: Compile Time Polymorphism

### (Method Overloading)

Here the method name is the same
But parameters are different.

So Java decides **at compile time** which one to use.

### Example: Calculator adding numbers

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}

class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();

        System.out.println(calc.add(2, 3));       // 5
        System.out.println(calc.add(1, 2, 3));    // 6
    }
}
```

Same method name
Different parameters
Java understands which one to call

This is **overloading**.

---

# ⭐ Type 2: Runtime Polymorphism

### (Method Overriding)

Here:

* Parent class has a method
* Child class writes its own version

Java decides **at runtime** which one to call.

### Example: Animals making sounds

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    void sound() {
        System.out.println("Cat meows");
    }
}

class Main {
    public static void main(String[] args) {

        Animal a;

        a = new Dog();
        a.sound();   // Dog barks

        a = new Cat();
        a.sound();   // Cat meows
    }
}
```

Here the reference is of type `Animal`
But the object changes

So behavior changes.

This is **overriding**.

---

## Why is this useful?

Because you can write one common code like:

```java
Animal a = new Dog();
a.sound();
```

Later switch it to:

```java
a = new Cat();
a.sound();
```

No extra code needed 👍

---

# 🎁 Advantages of Polymorphism

### 1. Reusability

Same code works for many objects.

### 2. Flexibility

Behavior can change at runtime.

### 3. Easy to extend

You can add new classes without changing old code.

---

# ⚠ Possible Disadvantages

### 1. Debugging can be confusing

Sometimes it is not clear which method is running.

### 2. Slight performance cost

Runtime decisions take a little time
(usually not a problem in real life)

---

# 🧠 Key Concepts To Remember

| Concept                   | Meaning                                |
| ------------------------- | -------------------------------------- |
| Overloading               | Same method name, different parameters |
| Overriding                | Child class changes parent method      |
| Compile time polymorphism | Decided before running                 |
| Runtime polymorphism      | Decided while running                  |

---

# ✅ TLDR Summary (Important Points)

* Polymorphism means **many forms**
* Same name, different behavior
* Two main types:

### Compile Time

* Done using **method overloading**
* Decided before program runs

### Runtime

* Done using **method overriding**

* Decided while program runs

* Helps make code flexible and reusable

* Sometimes debugging becomes harder

* Very important in Object Oriented Programming 🙂



# Interview Questions: Intermediate Level

---

## 8. Can we override a static method?

**Answer:** No, you cannot override a static method.

Method overriding is based on **runtime polymorphism** (dynamic binding), where the method to be executed is determined by the actual object type at runtime.

- **Static methods belong to the class**, not to objects.
- They are resolved at **compile time** (static binding).
- The resolution is based on the **reference type**, not the object type.

If a child class defines a static method with the same signature as a static method in the parent class, it is called **Method Hiding**, not overriding.

### Example of Method Hiding

```java
class Parent {
    static void display() {
        System.out.println("Static in Parent");
    }
}

class Child extends Parent {
    // This hides the Parent's display(), it does NOT override it
    static void display() {
        System.out.println("Static in Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.display(); // Prints "Static in Parent" because reference type is Parent
    }
}
````

---

## 9. Can we overload static methods?

**Answer:** Yes, static methods can be overloaded.

Method overloading occurs within the same class and is determined by the method signature (name + parameter list).

Since overloading is resolved at compile time, the `static` keyword does not prevent you from having multiple static methods with the same name but different parameters.

### Example

```java
class MathUtils {
    static int add(int a, int b) { 
        return a + b; 
    }

    static double add(double a, double b) { 
        return a + b; 
    }
}
```

---

## 10. Can constructors be overloaded?

**Answer:** Yes, constructors can be overloaded.

Constructor overloading allows a class to be initialized in different ways depending on the data available at the time of object creation.

You define multiple constructors with different parameter lists.

### Example

```java
class Student {
    String name;
    int age;

    // Default Constructor
    Student() {
        this.name = "Unknown";
    }

    // Overloaded Constructor
    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

---

## 11. Can constructors be overridden?

**Answer:** No, constructors cannot be overridden.

* **Constructors are not inherited.**
* A method must be inherited to be overridden.

Also:

* A constructor must have the **same name as the class**.
* A parent constructor name cannot match the child class name.

So overriding is impossible.

However, a child constructor can call a parent constructor using `super()`.

---

## 12. What is Dynamic Method Dispatch?

**Answer:** Dynamic Method Dispatch is the mechanism by which a call to an overridden method is resolved at runtime rather than compile time.


It is the core concept behind **Runtime Polymorphism**.

When a parent class reference variable refers to a child class object:

* The method executed depends on the **actual object**, not the reference.

### Key Concepts

* **Upcasting:** Parent reference → Child object
* **Overriding:** Child provides its own version of a method

### Example

```java
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();  // Parent reference -> Child object
        a.sound();             // Output: "Dog barks"
    }
}
```

---

## 13. Does return type matter in overriding?

**Answer:** Yes, it matters.

For proper overriding:

* The return type must be the **same**
  or
* A **covariant return type** (a subtype of the parent return type)

If the return type is incompatible, you get a compilation error.

---

## 14. What is a Covariant Return Type?

**Answer:** A covariant return type allows an overriding method in a child class to return a subtype of the return type declared in the parent class method.


Before Java 5, the return type had to match exactly.

Now it allows cleaner code and avoids type-casting.

### Example

```java
class Animal {
    Animal get() {
        return this;
    }
}

class Dog extends Animal {
    // Covariant Return Type: Dog is a subtype of Animal
    @Override
    Dog get() {
        return this;
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        Dog d2 = d.get();  // No casting needed
    }
}
```


---