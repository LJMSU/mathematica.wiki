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
  - circumference = the circumference
  - diagonal = the length of the diagonal

Returns:

```
Rectangle { length: length, width: width }
```

Example:

```js
const rect = new mathematica.Rectangle(5, 8);
console.log(rect);
// expected: Rectangle { length: 5, width: 8 }

console.log(rect.area);
// expected: 40

console.log(rect.diagonal);
// expected: 9.433981132056603

console.log(rect.perimeter);
// expected: 26
```