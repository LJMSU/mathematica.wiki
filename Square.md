# Square

Description: creates a square object (syntactic sugar for `mathematica.Rectangle(n, n)`)

```js
mathematica.Square(length)
```
| parameters |      description     |  value |  default  |
|:----------:|:--------------------:|:------:|:---------:|
|   length   | length of the square | number | undefined |

Methods: 

- getters
  - area = the area of the square
  - circumference = the circumference
  - diagonal = the length of the diagonal

Returns:

```
Square { length: length, width: width }
```

Example:

```js
const square = new mathematica.Square(259878);
console.log(square);
// Square { length: 259878, width: 259878 }

console.log(square.area);
// 67536574884

console.log(square.diagonal);
// 367522.9921623952

console.log(square.perimeter);
// 1039512

```