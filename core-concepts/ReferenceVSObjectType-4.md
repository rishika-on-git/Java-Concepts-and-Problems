## Understanding “reference type” and “object type” in Java

When you create an object in Java, there are **two things happening**:

1. **The object that is created in memory**
2. **The variable (reference) that is used to point to that object**

Example:

```
Car c = new Car();
```

* `new Car()` → this creates a **Car object**
* `c` → this is a **reference** (a variable that points to the object)

So:

* **Object type = Car**
* **Reference type = Car**

Now compare:

```
Vehicle v = new Car();
```

* Object type = **Car**
* Reference type = **Vehicle**

So the **object is the same** in both cases: a Car.
Only the **reference type changes**.

Think of it like this:

* The **object** is the real thing (a real car).
* The **reference** is the lens you look through.

If you look through a **Vehicle lens**, you only see features common to all vehicles.
If you look through a **Car lens**, you see everything a car can do.

---

## Why does reference type matter?

Because Java checks at **compile time** (before running the program):

> “What methods are allowed for this reference type?”

So:

```
Car c = new Car();
```

The compiler says:

* c is a Car reference
* So you can use **Car methods + Vehicle methods (that are visible / inherited)**

But:

```
Vehicle v = new Car();
```

Now the compiler says:

* v is a Vehicle reference
* So you can use **only methods that Vehicle has**

Even though the actual object is still a Car.

---

## What about visibility?

A subclass (like Car) can use:

* public methods of Vehicle
* protected methods of Vehicle
* package-private methods (only if in same package)

But it **cannot** use:

* private methods of Vehicle

So even if the object is a Car, it still must respect access rules.

Example:

```
class Vehicle {
   public void drive(){}
   private void repair(){}
}

class Car extends Vehicle {
   public void music(){}
}
```

Then:

```
Car c = new Car();
c.drive();   // allowed
c.music();   // allowed
c.repair();  // NOT allowed (private)
```

---

## What happens at runtime?

Runtime means **when the program is actually running**.

Here the **object type** matters.

If both Vehicle and Car have a method with the same name:

```
class Vehicle {
   void start() { System.out.println("Vehicle starts"); }
}

class Car extends Vehicle {
   void start() { System.out.println("Car starts"); }
}
```

Then:

```
Vehicle v = new Car();
v.start();
```

The output will be:

```
Car starts
```

Because the real object is a Car.

So:

* **Compile time** → which methods can you call? (decided by reference type)
* **Runtime** → which version of the method runs? (decided by object type)

This is called **polymorphism**.

---

## So what’s the real difference?

### `Car c = new Car();`

You can use:

* Car features
* Vehicle features (that are visible)

### `Vehicle v = new Car();`

You can use:

* Only Vehicle features
  (But Car’s version runs if it overrides a method)

---

## Simple way to remember

* **Object type = what it really is**
* **Reference type = what Java lets you see**

---

## Why do we even need this?

Because sometimes we want to write code that works for **all Vehicles**, not just Cars.

Example:

```
Vehicle v = new Bike();
Vehicle v2 = new Car();
Vehicle v3 = new Bus();
```

Now we can store them together and treat them the same way.

---

## Final quick summary

* A **reference** is just a variable that points to an object.
* The **reference type** controls what you are allowed to use.
* The **object type** controls what actually happens at runtime.
* A subclass object contains superclass behavior, but must follow access rules.
* Polymorphism happens when a parent reference points to a child object.
