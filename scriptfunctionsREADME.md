

# JavaScript Functions

## 📌 Description
This repository contains basic JavaScript function examples. It covers normal functions, arrow functions, and callback functions with simple examples.

## 1. Normal Function

A normal function is a block of code designed to perform a particular task.

```javascript
function add(a, b) {
    console.log(a + b);
}

add(4, 7);
```

**Output:**
```text
11
```

Another example:

```javascript
function rev() {
    console.log("revanth");
}

rev();
```

**Output:**
```text
revanth
```

## 2. Arrow Function

An arrow function is a shorter way to write a function in JavaScript.

```javascript
const add1 = (a, b) => {
    console.log(a + b);
};

add1(1, 122344);
```

**Output:**
```text
122345
```

## 3. Callback Function

A callback function is a function passed as an argument to another function.

```javascript
function cal(a, b, callback) {
    let c = a + b;
    callback(c);
}

function dis(v) {
    console.log(v);
}

cal(6, 8, dis);
```

**Output:**
```text
14
```

## 4. Errors and Corrections

| Error | Reason | Correction |
|---|---|---|
| `missing ) after argument list` | Incorrect syntax in `console.log()` | Use `console.log("revanth");` |
| `Unexpected token ']'` | Extra closing square bracket | Remove `]` |
| `ad1 is not defined` | Incorrect function name | Use `add1()` |

## 5. What I Learned

- How to create and call normal functions.
- How to pass arguments to functions.
- How to use arrow functions.
- How to create callback functions.
- How to identify and correct JavaScript syntax errors.
- How to display output using `console.log()`.

## 🛠️ Technologies Used
- JavaScript
- Browser Console

## 👨‍💻 Author
**Revanth**

## 🎯 Conclusion
This practice helped me understand JavaScript functions, arrow functions, callbacks, and basic error handling.