# Classes in JavaScript

**Classes** in JavaScript are templates for creating objects.  
They allow developers to define properties and methods, making it easy to create multiple objects with similar behavior and organize code efficiently.

## Example

```javascript
// Defining a class
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  // Method
  greet() {
    console.log(`Hello, my name is ${this.name}`);
  }
}

// Creating objects
const person1 = new Person("Ali", 25);
const person2 = new Person("Sara", 22);

// Accessing properties and methods
console.log(person1.name); // Ali
person2.greet();           // Hello, my name is Sara
