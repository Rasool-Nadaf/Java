# 🚀 Java OOP Concepts – Simple & Highlighted Version

This file explains the **4 Pillars of OOP** in a simple way using `What`, `Why`, `When`, `Where`, and `How` format. Each section includes a real-life-style **example**.

---

## 🔒 1. **Encapsulation**

### 👉 What?
**Encapsulation** means **hiding internal data** and only allowing access through public methods.

### 👉 Why?
To **protect data** and **control how it's accessed or changed**.

### 👉 When?
Use when you want to **secure important data**, like password, balance, etc.

### 👉 Where?
Used in **banking apps**, **login systems**, **payment gateways**.

### 👉 How?
Use `private` variables and access them using `public` **getters/setters**.

### ✅ Example:
```java
class Bank {
    private int balance = 1000;

    public int getBalance() {
        return balance;
    }

    public void deposit(int amount) {
        balance += amount;
    }
}
```

---

## 🎭 2. **Abstraction**

### 👉 What?
**Abstraction** means **hiding the internal implementation** and only showing the required things.

### 👉 Why?
To **reduce complexity** and make code **user-friendly**.

### 👉 When?
When you want to **hide logic**, and just show **what a method does**.

### 👉 Where?
Used in **ATM machine**, **car driving (brake, gear)**, etc.

### 👉 How?
Use `abstract` class or `interface` to hide implementation.

### ✅ Example:
```java
abstract class Animal {
    abstract void sound();
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }
}
```

---

## 🧬 3. **Inheritance**

### 👉 What?
**Inheritance** means one class **gets properties and methods** from another class.

### 👉 Why?
To **reuse existing code** and avoid writing the same code again.

### 👉 When?
When classes share **common things** (like name, age, etc).

### 👉 Where?
Used in **school system**, **employee system**, etc.

### 👉 How?
Use the `extends` keyword.

### ✅ Example:
```java
class Person {
    String name;

    void speak() {
        System.out.println("Speaking");
    }
}

class Student extends Person {
    void study() {
        System.out.println("Studying");
    }
}
```

---

## 🔁 4. **Polymorphism**

### 👉 What?
**Polymorphism** means "**one name, many forms**" — the **same method** doing **different things**.

### 👉 Why?
To use **the same method in multiple ways**.

### 👉 When?
When you need a method that does **different things based on context**.

### 👉 Where?
Used in **games**, **media apps**, **printing systems**, etc.

### 👉 How?
Use **method overloading** (same method name, different parameters) and **method overriding** (same method in parent/child).

### ✅ Example (Overloading):
```java
class Print {
    void show(String text) {
        System.out.println(text);
    }

    void show(int num) {
        System.out.println(num);
    }
}
```

### ✅ Example (Overriding):
```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Cat extends Animal {
    void sound() {
        System.out.println("Cat meows");
    }
}
```

---

## 📌 Summary Table

| Concept        | What it Does                  | How it Helps              | Java Keyword         |
|----------------|-------------------------------|---------------------------|-----------------------|
| Encapsulation  | Hides data                    | Protects data             | `private`, `public`   |
| Abstraction    | Hides logic                   | Simplifies usage          | `abstract`, `interface` |
| Inheritance    | Shares code from parent class | Reuses code               | `extends`             |
| Polymorphism   | Same method, many actions     | Flexible behavior         | Overloading, Overriding |

---

🧠 This README is made in simple language for quick learning and interview preparation.
