# Java Constructors - Quick Reference

## Core Concept
A **constructor** is a special method that initializes objects. It has the **same name as the class** and **no return type**.

```java
class Book {
    String name;
    
    // Constructor
    Book() {
        name = "Unknown";
    }
}
```

---

## Types of Constructors

### 1. Default Constructor (No Arguments)

**Case A: Java provides it automatically if you don't write any constructor**

```java
class Book {
    String name;
    int pages;
    
    void show() {
        System.out.println("Name: " + name + ", Pages: " + pages);
    }
}

// Usage
Book b = new Book(); 
b.show(); // Output: Name: null, Pages: 0
```

**Default values:** int → 0, double → 0.0, boolean → false, objects → null

**Case B: You can write your own default constructor**

```java
class Book {
    String name;
    int pages;
    
    Book() {
        name = "Unknown Book";
        pages = 100;
    }
    
    void show() {
        System.out.println("Name: " + name + ", Pages: " + pages);
    }
}

// Usage
Book b = new Book();
b.show(); // Output: Name: Unknown Book, Pages: 100
```

**When to use:** Need default/initial values for all objects

---

### 2. Parameterized Constructor

Accepts values when creating the object.

```java
class Laptop {
    String brand;
    int price;
    
    Laptop(String b, int p) {
        brand = b;
        price = p;
    }
    
    void show() {
        System.out.println("Brand: " + brand + ", Price: " + price);
    }
}

// Usage
Laptop l1 = new Laptop("Dell", 65000);
Laptop l2 = new Laptop("HP", 55000);
l1.show(); // Output: Brand: Dell, Price: 65000
l2.show(); // Output: Brand: HP, Price: 55000
```

**When to use:** Different values for each object

---

### 3. Copy Constructor

Creates a new object by copying an existing one. Java doesn't provide this automatically.

```java
class Laptop {
    String brand;
    int price;
    
    // Regular constructor
    Laptop(String b, int p) {
        brand = b;
        price = p;
    }
    
    // Copy constructor
    Laptop(Laptop other) {
        brand = other.brand;
        price = other.price;
    }
    
    void show() {
        System.out.println("Brand: " + brand + ", Price: " + price);
    }
}

// Usage
Laptop l1 = new Laptop("HP", 55000);
Laptop l2 = new Laptop(l1); // Copy l1
l2.show(); // Output: Brand: HP, Price: 55000
```

**⚠️ Warning:** Watch for shallow copy with arrays/objects!

```java
class Data {
    int[] arr;
    
    Data(int[] a) {
        arr = a;
    }
    
    // Shallow copy - BOTH objects share same array
    Data(Data d) {
        arr = d.arr; // ❌ Both point to same array
    }
    
    // Deep copy - Each object gets its own array
    Data deepCopy(Data d) {
        arr = d.arr.clone(); // ✅ Separate arrays
    }
}
```

**When to use:** Clone objects, create backup copies
If you do shallow copy then changes in one object would also affect another since both point to same reference. If this behaviour is not intended we use deep copy instead.

---

### 4. Private Constructor (Singleton Pattern)

Prevents object creation from outside the class. Only one instance exists.

```java
class AppConfig {
    private static AppConfig instance;
    
    // Private constructor
    private AppConfig() { }
    
    // Public method to get the single instance
    public static AppConfig getConfig() {
        if (instance == null) {
            instance = new AppConfig();
        }
        return instance;
    }
}

// Usage
AppConfig c1 = AppConfig.getConfig();
AppConfig c2 = AppConfig.getConfig();
System.out.println(c1 == c2); // Output: true (same object)
```

**When to use:** 
- Database connections
- Configuration settings
- Logging services
- Factory classes

---

## Important Patterns & Techniques

### Constructor Overloading

Multiple constructors with different parameters.

```java
class Student {
    String name;
    int age;
    
    // No-arg constructor
    Student() {
        name = "Unknown";
        age = 18;
    }
    
    // One parameter
    Student(String n) {
        name = n;
        age = 18;
    }
    
    // Two parameters
    Student(String n, int a) {
        name = n;
        age = a;
    }
}

// Usage
Student s1 = new Student();              // Uses first constructor
Student s2 = new Student("Alice");       // Uses second constructor
Student s3 = new Student("Bob", 20);     // Uses third constructor
```

---

### Constructor Chaining with `this()`

Call another constructor in the same class.

```java
class Student {
    String name;
    int age;
    
    // Main constructor
    Student(String n, int a) {
        name = n;
        age = a;
    }
    
    // Calls main constructor with default values
    Student() {
        this("Guest", 18);
    }
    
    // Calls main constructor with default age
    Student(String n) {
        this(n, 18);
    }
}
```

**Rule:** `this()` must be the **first statement** in constructor

---

### Parent Constructor with `super()`

Call parent class constructor in inheritance.

```java
class Animal {
    String type;
    
    Animal() {
        System.out.println("Animal created");
    }
    
    Animal(String t) {
        type = t;
        System.out.println("Animal type: " + type);
    }
}

class Dog extends Animal {
    String breed;
    
    Dog() {
        super();  // Calls Animal()
        System.out.println("Dog created");
    }
    
    Dog(String b) {
        super("Mammal");  // Calls Animal(String)
        breed = b;
        System.out.println("Dog breed: " + breed);
    }
}

// Usage
Dog d = new Dog("Labrador");
// Output:
// Animal type: Mammal
// Dog breed: Labrador
```

**Rule:** `super()` must be the **first statement** in constructor. If not specified, Java automatically calls `super()`

---

### Constructor Validation

Keep objects valid by checking inputs.

```java
class Account {
    int balance;
    
    Account(int amount) {
        if (amount < 0) {
            throw new IllegalArgumentException("Balance cannot be negative");
        }
        balance = amount;
    }
}

class BankAccount {
    String accountNumber;
    int balance;
    
    BankAccount(String accNum, int bal) {
        if (accNum == null || accNum.isEmpty()) {
            throw new IllegalArgumentException("Account number required");
        }
        if (bal < 1000) {
            throw new IllegalArgumentException("Minimum balance is 1000");
        }
        accountNumber = accNum;
        balance = bal;
    }
}
```

**Best practice:** Validate all inputs in constructor to ensure object is always in valid state

---

## Quick Rules

| Rule | Explanation |
|------|-------------|
| ✅ Can be overloaded | Multiple constructors with different parameters |
| ✅ Can use `this()` | Call another constructor in same class |
| ✅ Can use `super()` | Call parent class constructor |
| ✅ Can have any access modifier | public, private, protected, default |
| ❌ Cannot be static | Constructors belong to objects, not class |
| ❌ Cannot be final | Constructors are not inherited anyway |
| ❌ Cannot be abstract | Must have implementation |
| ❌ Cannot have return type | Not even `void` |
| ❌ Cannot be inherited | But child can call parent with `super()` |

---

## ❌ Constructors cannot be static  
**Reason:**  
Static things belong to the **class**, but constructors belong to the **object**.  
A constructor runs **only when an object is created**, so it cannot be static.

**Example idea (not code):**  
`new Car()` → constructor runs for that **Car object**, not for the whole class.

---

## ❌ Constructors cannot be final  
**Reason:**  
`final` means something **cannot be overridden or inherited**.  
But constructors are **not inherited anyway**, so `final` has no meaning here.

So Java simply does not allow it.

---

## ❌ Constructors cannot be abstract  
**Reason:**  
`abstract` means **no implementation — must be overridden**.  
But constructors **must run and must have code** to initialize an object.

So they must be **fully implemented**, not abstract.

---

## ❌ Constructors cannot have a return type (not even void)  
**Reason:**  
A constructor’s job is only to **create an object and set its values**.  
It does **not return anything**, not even `void`.

If you add a return type, it becomes a **normal method**, not a constructor.

---

## ❌ Constructors are not inherited  
**Reason:**  
When a child class extends a parent class, it does **not** inherit the parent’s constructors.

But…

### ✅ The child can still call the parent constructor using `super()`

This ensures:

- The **parent part** of the object is created first  
- Then the **child part** is created  

So object creation happens in the correct order.


## Common Mistakes

### ❌ Mistake 1: Creating only parameterized constructor

```java
class Test {
    int x;
    
    Test(int n) {
        x = n;
    }
}

// ERROR: Default constructor not available
Test t = new Test(); // ❌ Compilation error
```

**Fix:** Either add default constructor or always pass parameters

---

### ❌ Mistake 2: Shallow copy in copy constructor

```java
class Data {
    int[] arr;
    
    Data(Data d) {
        arr = d.arr; // ❌ Both objects share same array
    }
}
```

**Fix:** Deep copy for arrays/objects

```java
Data(Data d) {
    arr = d.arr.clone(); // ✅ Each object has own array
}
```

---

### ❌ Mistake 3: Not validating inputs

```java
class User {
    String email;
    
    User(String e) {
        email = e; // ❌ No validation
    }
}
```

**Fix:** Always validate

```java
User(String e) {
    if (e == null || !e.contains("@")) {
        throw new IllegalArgumentException("Invalid email");
    }
    email = e; // ✅ Validated
}
```

---

## Interview Quick Answers

**Q: Can a constructor be final, static, or abstract?**  
A: No. Constructors are not inherited (so `final` is meaningless), belong to objects (so cannot be `static`), and must have implementation (so cannot be `abstract`).

**Q: What happens if you only write a parameterized constructor?**  
A: Java will NOT create a default constructor. You must explicitly add one if needed.

**Q: Which constructor runs first in inheritance?**  
A: Parent constructor always runs first (automatically or via `super()`).

**Q: Can constructor return a value?**  
A: No, but you can use `return;` to exit early.

```java
Box(int size) {
    if (size < 0) {
        System.out.println("Invalid size");
        return; // Exit constructor early
    }
    this.size = size;
}
```

**Q: Are constructors inherited?**  
A: No. Child classes cannot inherit constructors, but can call parent constructors using `super()`.

**Q: Can constructor be synchronized?**  
A: Technically yes, but unnecessary. Object creation is already thread-safe.

---

## Real-World Usage Examples

### Example 1: Validation in URL Shortener

```java
class ShortenedLink {
    private String originalUrl;
    private String shortCode;
    
    ShortenedLink(String url, String code) {
        // Validate URL
        if (url == null || url.isBlank()) {
            throw new IllegalArgumentException("URL cannot be empty");
        }
        if (!url.startsWith("http")) {
            throw new IllegalArgumentException("URL must start with http/https");
        }
        
        // Validate short code
        if (code == null || code.length() < 6) {
            throw new IllegalArgumentException("Code must be at least 6 characters");
        }
        
        this.originalUrl = url;
        this.shortCode = code;
    }
}
```

### Example 2: Builder Pattern Alternative

```java
class User {
    private String name;
    private String email;
    private int age;
    
    // Multiple constructors for flexibility
    User(String name) {
        this(name, null, 18);
    }
    
    User(String name, String email) {
        this(name, email, 18);
    }
    
    User(String name, String email, int age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }
}
```

### Example 3: Dependency Injection

```java
class OrderService {
    private PaymentGateway gateway;
    private EmailService emailService;
    
    // Constructor injection - dependencies provided at creation
    OrderService(PaymentGateway gateway, EmailService emailService) {
        if (gateway == null || emailService == null) {
            throw new IllegalArgumentException("Dependencies cannot be null");
        }
        this.gateway = gateway;
        this.emailService = emailService;
    }
}
```

---

## Summary

**Constructors initialize objects and keep them valid.**

**Key takeaways:**
- Same name as class, no return type
- Called automatically with `new`
- Use for validation and setting initial state
- Can be overloaded for flexibility
- Private constructors for Singleton pattern
- Always validate inputs to keep objects valid
