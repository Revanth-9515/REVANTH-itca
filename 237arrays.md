JavaScript Practice – Arrays, Loops, Destructuring & Array Methods
📌 About This Repository

This repository contains my JavaScript practice programs and notes. I am learning JavaScript fundamentals through hands-on coding and experimenting with different methods in the browser console.

1. Array Declaration

An array is used to store multiple values in a single variable.

javascript
let a = [1, 2, 3, 4, 5, 6, 7, 8];

2. JavaScript Array Methods
push()

Adds an element at the end of an array.

javascript
a.push(12);
console.log(a);


Output:

text
[1, 2, 3, 4, 5, 6, 7, 8, 12]

pop()

Removes the last element from an array.

javascript
a.pop();
console.log(a);


Output:

text
[1, 2, 3, 4, 5, 6, 7, 8]

shift()

Removes the first element from an array.

javascript
a.shift();
console.log(a);


Output:

text
[2, 3, 4, 5, 6, 7, 8]

unshift()

Adds an element at the beginning of an array.

javascript
a.unshift(1);
console.log(a);


Output:

text
[1, 2, 3, 4, 5, 6, 7, 8]

includes()

Checks whether an element exists in an array.

javascript
console.log(a.includes(3));  // true
console.log(a.includes(45)); // false

slice()

Returns a portion of an array without modifying the original array.

javascript
console.log(a.slice(1, 3));


Output:

text
[2, 3]


Note: The ending index is excluded.

splice()

Adds, removes, or replaces elements in an array.

javascript
a.splice(2, 1, 50);
console.log(a);


Output:

text
[1, 2, 50, 4, 5, 6, 7, 8]


Explanation:

2 – Starting index.
1 – Number of elements to remove.
50 – New element to insert.
3. for...in Loop

The for...in loop iterates over the keys or indexes of an object or array.

Example with Array
javascript
let a = [1, 2, 3, 4, 5, 6, 7, 8];

for (let i in a) {
    console.log(i);
}


Output:

text
0
1
2
3
4
5
6
7

Example with String
javascript
let b = "revanth";

for (let i in b) {
    console.log(i);
}


Output:

text
0
1
2
3
4
5
6


Note: for...in returns indexes or property keys, not the actual values.

4. for...of Loop

The for...of loop iterates over the actual values of an iterable.

Example with Array
javascript
let a = [1, 2, 3, 4, 5, 6, 7, 8];

for (let i of a) {
    console.log(i);
}


Output:

text
1
2
3
4
5
6
7
8

Example with String
javascript
let b = "revanth";

for (let i of b) {
    console.log(i);
}


Output:

text
r
e
v
a
n
t
h


Note: for...of returns actual values instead of indexes.

5. forEach() Method

The forEach() method executes a callback function for every element in an array.

javascript
let r = ["viswanth", "vijay", "reva"];

r.forEach(function(c) {
    console.log(c);
});


Output:

text
viswanth
vijay
reva


Using Arrow Function:

javascript
r.forEach((c) => {
    console.log(c);
});


Important: forEach() is an array method. It does not work directly on strings.

6. Array Destructuring

Array destructuring allows us to extract values from an array and assign them to variables.

javascript
let r = ["viswanth", "vijay", "reva"];

let [a, b, c] = r;

console.log(a); // viswanth
console.log(b); // vijay
console.log(c); // reva

String Destructuring

Strings are iterable, so they can also be destructured.

javascript
let b = "revanth";

let [x, y, z] = b;

console.log(x); // r
console.log(y); // e
console.log(z); // v

7. Object Declaration

Objects store data in key-value pairs.

javascript
let std = {
    name: "mani",
    age: 25
};

console.log(std);

8. Object Destructuring

Object destructuring extracts properties from an object into variables.

javascript
let std = {
    name: "mani",
    age: 25
};

let { name, age } = std;

console.log(name); // mani
console.log(age);  // 25


Note: Object destructuring uses property names, whereas array destructuring uses positions.

9. map() Method

The map() method creates a new array by performing an operation on every element of the original array.

javascript
let s = [1, 2, 3, 4, 5, 6, 7];

let sq = s.map((num) => {
    return num * 2;
});

console.log(s);  // Original array
console.log(sq); // New array


Output:

text
[1, 2, 3, 4, 5, 6, 7]

[2, 4, 6, 8, 10, 12, 14]


Note: map() does not modify the original array. It returns a new array.

10. filter() Method

The filter() method creates a new array containing only the elements that satisfy a condition.

javascript
let sq = [2, 4, 6, 8, 10, 12, 14];

let num = sq.filter((n) => {
    return n % 4 === 0;
});

console.log(num);


Output:

text
[4, 8, 12]


Explanation:

n % 4 === 0 checks whether a number is divisible by 4.
Only matching elements are included in the new array.
11. Difference Between map() and filter()
map()

Returns a new array with transformed values.

javascript
let num = [1, 2, 3, 4];

let result = num.map((n) => {
    return n * 2;
});

console.log(result);


Output:

text
[2, 4, 6, 8]

filter()

Returns a new array containing elements that satisfy a condition.

javascript
let num = [1, 2, 3, 4];

let result = num.filter((n) => {
    return n % 2 === 0;
});

console.log(result);


Output:

text
[2, 4]

12. Common Errors and Their Solutions
Error	Reason	Solution
b.forEach is not a function	forEach is not directly available on strings	Convert the string into an array if needed
Invalid destructuring assignment target	Numbers cannot be used as variable names in destructuring	Use valid variable names
Unexpected identifier 'age'	Missing comma between object properties	Add a comma
a.map is not a function	The variable a was not an array at that point	Check the variable's value and type
Malformed arrow function parameter list	Incorrect arrow function syntax	Use (n) => {}
Correct Examples
javascript
// Incorrect
let [1, 2, 3] = r;

// Correct
let [a, b, c] = r;

// Incorrect
let std = { name: "mani" age: 25 };

// Correct
let std = { name: "mani", age: 25 };

// Incorrect
let num = sq.filter(n) => { return n % 4 === 0 };

// Correct
let num = sq.filter((n) => {
    return n % 4 === 0;
});

13. Quick Revision
Method	Purpose
push()	Adds an element at the end
pop()	Removes the last element
shift()	Removes the first element
unshift()	Adds an element at the beginning
includes()	Checks whether an element exists
slice()	Extracts a portion of an array
splice()	Adds, removes, or replaces elements
for...in	Iterates over keys/indexes
for...of	Iterates over values
forEach()	Executes a function for each array element
map()	Creates a new transformed array
filter()	Creates a new filtered array
Array destructuring	Extracts array elements into variables
Object destructuring	Extracts object properties into variables
14. What I Learned

Through this practice, I learned:

How to declare and manipulate arrays.
How to use JavaScript array methods.
Difference between for...in and for...of.
How to use the forEach() method.
How to perform array and object destructuring.
How to use map() and filter().
How to identify and fix common JavaScript errors.
15. Technologies Used
JavaScript (ES6+)
Browser Developer Console

Learning Journey: JavaScript Fundamentals

I will continue updating this repository as I learn more JavaScript concepts and practice coding examples.

⭐ Thank you for visiting my repository!