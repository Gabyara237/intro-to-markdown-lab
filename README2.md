# How to create, access and modify an object in JavaScript

![Laptop open on a table showing code, with a small plant next to it](https://images.unsplash.com/photo-1546464033-5b15cf1168f1?q=80&w=2762&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

One of the most important data structures in JavaScript is the object, Object allow us to store information in a structured way using **key-value** pairs. Learn by example how to create, access and modify objects with this short tutorial. 

## 1. What is an object in JavaScript?
An object in JavaScript is a collection of properties where each property has a **key** and a **value**.

## 2. How to create an object

The most common way to create an object in JavaScript is to use an object literal, which consists of writing ***curly braces {}*** and inside it adding the properties.

Now we are going to create an object called ***sport*** 

```javascript
const sport = {
    name: "badminton",
    type: "racket sport",
    courtSize: "13.4m x 5.18m",
    players: 2,
    equipment: ["racquet", "shuttlecock", "net"]
};
```

In an object literal:

* Each line is a property
* The word before the colon (name, type, courtSize, players, equipment) is the ***key***
* The value after the colon is the ***value***
* Properties are separated by commas


## 3. How to access object properties

There are two ways to access the properties of an object:

* Dot notation 

```javascript
console.log(sport.name);  // Output: badminton
console.log(sport.players);  // Output: 2
```

* Bracket notation 

```javascript
console.log(sport["type"]); // Output: racket sport
```

> Tip: Bracket notation is very useful for accessing dynamic keys.

## 4. How to modify an object

Next we will show you how you can update the value of any property or add new ones to an object, and as an example we will use our object called ***sport***.

* Updating an existing property

You just type your object name followed by a dot plus the name of the key you want to update and after the equal sign ***(=)***  you add the new value.

```javascript
sport.players = 4;   // Doubles modality
sport.name = "Badminton";
```

* Adding a new property

In this case you type your object name followed by a dot plus the name of the new key you want to add to the object and after the equal sign ***(=)*** you add the value you want to assign to it. 

```javascript
sport.olympicSport = true;
```

* Deleting a property

To delete a property you type the reserved word ***delete*** followed by the object name, dot and key. 

``` javascript
delete sport.courtSize;
```


For more information on objects and how they are used in JS, check out the [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects).
