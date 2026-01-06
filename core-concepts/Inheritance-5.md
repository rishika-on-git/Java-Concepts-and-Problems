# Inheritance in Java and Its Types

Inheritance is one of the main ideas in Object Oriented Programming (OOP).
It means one class can use the properties and behavior of another class.

The class that gives features is called the parent class (or base class).
The class that receives features is called the child class (or derived class).

The child class can:

* reuse code from the parent class
* add new features
* change behavior if needed

This helps reduce repeated code and makes programs easier to update.

---

## 1. Single Inheritance

In single inheritance, one child class inherits from one parent class.

### Example

```java
class Vehicle {
    void start() {
        System.out.println("Vehicle starts");
    }
}

class Car extends Vehicle {
    void honk() {
        System.out.println("Car honks");
    }
}

class Main {
    public static void main(String[] args) {
        Car c = new Car();
        c.start();
        c.honk();
    }
}
```

Key ideas:

* Only one parent class
* Simple to understand

---

## 2. Multilevel Inheritance

Here a class inherits from another child class.
So it forms a chain.

### Example

```java
class Animal {
    void breathe() {
        System.out.println("Animal breathes");
    }
}

class Dog extends Animal {
    void run() {
        System.out.println("Dog runs");
    }
}

class Puppy extends Dog {
    void sleep() {
        System.out.println("Puppy sleeps");
    }
}

class Main {
    public static void main(String[] args) {
        Puppy p = new Puppy();
        p.breathe();
        p.run();
        p.sleep();
    }
}
```

Key ideas:

* Parent → Child → Grandchild chain
* Each level adds more features

---

## 3. Hierarchical Inheritance

Here one parent class is shared by many child classes.

### Example

```java
class Animal {
    void eat() {
        System.out.println("Animal eats food");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}

class Cow extends Animal {
    void moo() {
        System.out.println("Cow moos");
    }
}

class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.bark();

        Cow c = new Cow();
        c.eat();
        c.moo();
    }
}
```

Key ideas:

* One parent
* Many children
* Shared features

---

## 4. Multiple Inheritance (Using Interfaces)

Java does not allow multiple inheritance with classes.
This avoids confusion when two parents have the same method.

But Java allows multiple inheritance using interfaces.

### Example

```java
interface MusicPlayer {
    void playMusic();
}

interface Camera {
    void takePhoto();
}

class Smartphone implements MusicPlayer, Camera {
    public void playMusic() {
        System.out.println("Playing music");
    }

    public void takePhoto() {
        System.out.println("Taking photo");
    }
}

class Main {
    public static void main(String[] args) {
        Smartphone s = new Smartphone();
        s.playMusic();
        s.takePhoto();
    }
}
```

Key idea:

* One class
* Many interfaces
* No confusion

---

## 5. Hybrid Inheritance

Hybrid inheritance is a mix of different inheritance types.
In Java, this is possible only by combining classes and interfaces.

### Example

```java
class Person {
    void speak() {
        System.out.println("Person speaks");
    }
}

interface Coder {
    void code();
}

interface Gamer {
    void play();
}

class Student extends Person implements Coder, Gamer {
    public void code() {
        System.out.println("Student codes");
    }

    public void play() {
        System.out.println("Student plays games");
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.speak();
        s.code();
        s.play();
    }
}
```

---

# Advantages of Inheritance

### 1. Code Reuse

You do not write the same code again.

### 2. Easy Maintenance

Fix in parent class → works everywhere.

### 3. Extensible

You can add new features easily.

### 4. Supports Polymorphism

Same function name. Different behavior.

---

# Disadvantages of Inheritance

### 1. Tight Coupling

Changes in parent may break child classes.

### 2. More Complexity

Too many levels become hard to manage.

### 3. Less Flexibility

Child depends on parent design.

---

# Conclusion

Inheritance helps us:

* write cleaner code
* avoid repetition
* organize programs

But it should be used carefully.
Too much inheritance can make programs hard to understand.

---

# TL;DR

* Inheritance lets one class use another class’s code
* Parent class → gives features
* Child class → receives features
* Types:

  * Single
  * Multilevel
  * Hierarchical
  * Multiple (via interfaces)
  * Hybrid
* Benefits: reuse, cleaner code
* Risks: tight coupling, complexity

