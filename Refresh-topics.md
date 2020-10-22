Because I didn't follow the technical subjects of Block Tech the previous academic year, I was advised to follow the 'Refresh topics' of the [Tech Track website](https://cmda-tt.github.io/course-20-21/resources/) in order to be up-to-date with my knowledge.
<br><br>
So far I have refreshed the subjects below:

- Learn how GitHub works;
- Learn Markdown;
- Basic JavaScript via FreeCodeCamp (78% completed at the time of writing);
- I followed the ["Learning ECMAScript 6+ (ES6+)"](https://www.linkedin.com/learning/learning-ecmascript-6-plus-es6-plus/using-modern-javascript-today?u=2132228) course on LinkedIn Learning;
- Terminal lecture by Robert. 

## Notes
### Maps

```js
let course = new Map(); //Create Map 

course.set("string", {objectName: "value"}); //Set a value to a Map item
course.set("aNewString", {objectName: "newValue"});

console.log(course); //Returns all items from this Map
console.log(course.string); //Will NOT return the object "string"
console.log(course.get("string")); //WILL return the object "string" from the map

let details = new Map([
	["string", {objectName: "value"}], 
	[2, ["arrayItem1", "arrayItem2"]]
]);

console.log(details.size); //Number of items that are in that Map

details.forEach(function(item) {
	console.log(item); //Console logs each item

})
```
### Set

```js
let books = new Set();
books.add("Pride and Prejudice");
books.add("War and Peace");

console.log(books);
//Returns the Set with two books

console.log(books.size);
//Returns the number of items in the set. Which in this case is 2.

console.log(books.has("Oliver Twist")); 
//Returns false

```

### Spread
```js
let cats = ["Biscuit", "Jungle"];
let dogs = ["Stella", "Camper"];

let animals = ["Smokey", "Miro", cats, dogs];
//This will generate an array with two nested arrays.

let animals = ["Smokey", "Miro", ...cats, ...dogs];
//Will spread the cats and dogs array-items into this animals array. 

//ALSO WORKS WITH OBJECTS:

const overdag = {
	ontbijt: "havermout",
	lunch: "broodje pindakaas",
};

const nacht = "macaroni ham kaas";

const inpakkenMaaltijden = {
	...overdag,
  nacht
};

//Now the first object and the second string are combined into one object.
```

### Destructuring arrays

Assign a variable name to a position in an array.

```js
let [eerste, tweede] = ["Amsterdam", "Rotterdam", "Alkmaar", "Haarlem"];
console.log(eerste); //Will return Amsterdam
console.log(tweede); //Will return Rotterdam 

let [eerste, , , vierde] = ["Amsterdam", "Rotterdam", "Alkmaar", "Haarlem"];
//Use empty commas to skip items

console.log(vierde); // Will return Haarlem
```

### Includes

Search if something is part of an array. Returns `true` or `false` 

```js
let steden = ["Amsterdam", "Rotterdam", "Alkmaar", "Haarlem"];

console.log(steden.includes("Amsterdam")); //Returns true
console.log(steden.includes("Venlo")); //Returns false
```

### Object literals

In stead of writing this:

```js
function skier(naam, geluid) {
	return {
		naam: naam,
		geluid: geluid,
		console.log(`${geluid}! ${geluid}!`);
	};
}
```

You can just write this:

```js
function skier(naam, geluid) {
	return {
		naam,
		geluid,
	};
}
```

### For/of loop

Creates a loop that iterates over iterable objecs, such as strings, arrays, maps and sets. Use it in stead of a forEach loop.

```js
for (let letters of "Java") {
	console.log(lettters);
}
//Output: J a v a 

let onderwerpen: ["JavaScript", "Node", "CSS"];

for (let onderwerp of onderwerpen) {
 console.log(onderwerp);
}
//Output: JavaScript Node CSS

let onderwerpen = new Map();
onderwerpen.set("HTML", "/onderwerp/html");
onderwerpen.set("CSS", "/onderwerp/CSS");
onderwerpen.set("JavaScript", "/onderwerp/javascript");

//KEYS() OPTION
for (let onderwerp of onderwerpen.keys()) {
 console.log(onderwerp);
}
//Will return the key of each object in the map (HTML, CSS, JavaScript)

//VALUES() OPTION
for (let route of onderwerpen.values()) {
	console.log(`The course description can be found at ${route}`);
}
```

### Classess and constructors

If you ever need to repeat the generation of objects, for instance when creating users or products, you can use the javascript `class` option. With this you can create multiple objects of the same type. The `constructor` will create the actual new objects for the user/product, etc. 

```js
class Vehicle = {
	constructor(description, wheels) {
		this.description = description;
		this.wheels = wheels;
	}
}

let coolSkiVan = new Vehicle("cool ski van", 4); 
//Generates a new object with the name coolSkiVan
```

### Class inheritance

Using a previously declared class to generate a new class. 

```js
class SemiTruck extends Vehicle {
	constructor() {
		super("semi truck", 18);
	}
}

let groceryStoreSemi = new SemiTruck();
```

`pop()` removes the last item from an array. `shift()` will remove the first item of an array. `unshift()` will add elements to the beginning of the array. `push()` takes one or more parameters and "pushes" them onto the end of the array.

### Terminal
- `pwd` shows you where you are (in what folder)

- `cd` change directory, moves to a new directory

- `cd ..` move up a directory

- `mkdir` make a new directory

- `ls` list files that are in the directory 

- `touch` (filename) will create a new file

- `cmd k` clears out previously entered commands and results
<br><br>

> I will keep adding new notes as I learn new things. 