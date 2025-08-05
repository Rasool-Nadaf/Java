# Java Class Concept

This project explains the concept of **class** in java using 5Ws
---

## ✅ What is Class?

A **class** is structure or blueprint in java that defines the properties and methods of objects.
- - -

## 📍 Where is Class used?

Classes are used **everywhere in java** as java is **Object-Oriented Programming** language.
They are used to:
- Organize code
- Reuse logic
- Create real world models in code
- - -

## ⚙️ How to create and Use a Class?

// Define a class
public class Person {
    // Properties
    string name;
    int age;
    // Method
    void sayHello(){
        System.out.println("Hello, I am" + name);
    }
}

//Use the class
public class Main {
    public static void main(String[] args) {
        Person p = new Person(); //Create object
        p.name = "ABC"; //using property
        p.age = 22;     //using property
        p.sayHello();   //calling method 
        //output: Hello, I am ABC
    }
}


## 🕒When to use a class?

-You want to represent real-world objects
-You need to reuse code or structure
-You're working on larger applications that requires modular design

## ❓Why Use Classes?

-Modularity:Organize code in a clean way
-Reusability:Code can be reused using objects
-Scalability:Easy to manage large projects
-OOP Features
- - -

## Java Class Overview

🟢 **Class**: Blueprint of an object  
🔵 **Object**: Instance of a class  
🟡 **Property**: Variable inside class  
🔴 **Method**: Function inside class  
