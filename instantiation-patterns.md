[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)

## Functional

### How it works
* created by a function
  ```
  var makeAnimal = function(species, name) {};
  ```

* inside function, declare empty object 
  ```
  var makeAnimal = function(species) {
    var animal = {};
  };
  ```

* define the properties on that object
  ```
  var makeAnimal = function(species) {
    var animal = {};
    animal.species = species;
  };
  ```

* methods are defined the same way
  ```
  var makeAnimal = function(species) {
    var animal = {};
    animal.species = species;
    animal.growl = function() { console.log('grrrr') };
  };
  ```

* return that object
  ```
  var makeAnimal = function(species) {
    var animal = {};
    animal.species = species;
    animal.growl = function() { console.log('grrrr') };
    return animal;
  };
  ```

### Pros
* intuitive and easy-to-understand for JavaScript beginners
* properties are private since they are contained within closure scope

### Cons
* since all methods are contained within the function, all new instances create duplicated versions of the properties and methods in memory

## Functional-shared

### How it works
* 

### Pros
* 

### Cons
* 

## Prototypal

## Pseudoclassical

## ES6 Classes

