# Rectangle
Description: creates a rectangle object

```js
mathematica.Rectangle(length, width)
```
| parameters |       description       |
|:----------:|:-----------------------:|
|   length   | length of the rectangle |
|    width   |  width of the rectangle |
Methods: 

- getters
  - area = the area of the circle
  - perimeter = the perimeter
  - diagonal = the length of the diagonal

Returns:

```
Rectangle { length: length, width: width }
```

Example:

```js
const square = new mathematica.Square(259878);
console.log(square);
// expected: 
console.log(square.area);
// expected: 
console.log(square.diagonal);
console.log(square.perimeter);

Square { length: 259878, width: 259878 }
67536574884
367522.9921623952
1039512
```