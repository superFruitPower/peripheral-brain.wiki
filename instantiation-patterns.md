[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)

## Functional

### How it works
* created by a function
* inside function, declare empty object 
* define the properties on that object
* methods are defined the same way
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
* no convenient way to alter functionality of entire class

## Functional-shared

### How it works
* function with empty object
* define properties on object
* methods are defined in different object 
* extend original object with method object
* return original object
  ```
  var makeAnimal = function(species) {
    var animal = {};
    animal.species = species;
    animal.growl = animalMethods.growl;
    return animal;
  };

  var animalMethods = {
    growl: function() { console.log('grrrr') };
  };
  ```

### Pros
* improves memory management over functional instantiation by removing duplication of methods

### Cons
* still no convenient way to alter methods for all instances of class

## Prototypal

### How it works
* same as functional-shared but uses Object.create to attach methods
* Object.create returns new object that delegates failed property lookups to the object passed in as its argument
  ```
  var makeAnimal = function(species) {
    var animal = Object.create(animalMethods);
    animal.species = species;
    return animal;
  };

  var animalMethods = {
    growl: function() { console.log('grrrr') };
  };
  ```
### Pros
* new methods declared on the prototype (the original method object) becomes available to all existing and new instances without additional action
* every method is available to every instance without duplicating methods in memory

### Cons
* not much easier to comprehend compared to pseudoclassical and does not offer any obvious advantages over it, while being more code to type

## Pseudoclassical
### How it works
* create function
* assign properties to keyword `this`
* methods are assigned to prototype
* instantiate new instances with keyword `new`
  ```
  var Animal = function(species) {
    this.species = species;
  };

  Animal.prototype.growl = function() {
    console.log('grrrr');
  };
  ```
### Pros
* most optimized method of object creation

### Cons
* maybe a little less intuitive


## ES6 Classes
### How it works
* 
  ```
  class Animal {
    constructor(species) {
      this.species = species;
    }

    growl() {
      console.log('grrrr');
    }
  }
  ```

### Pros
* 

### Cons
* 


