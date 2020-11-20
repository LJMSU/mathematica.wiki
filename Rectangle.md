# Rectangle
Description: creates a rectangle object

```js
mathematica.Rectangle(length, width)
```
| parameters |       description       |  value |  default  |
|:----------:|:-----------------------:|:------:|:---------:|
|   length   | length of the rectangle | number | undefined |
|    width   |  width of the rectangle | number | undefined |

Methods: 

- getters
  - area = the area of the rectangle
  - perimeter = the perimeter
  - diagonal = the length of the diagonal

Returns:

```
Rectangle { length: length, width: width }
```

Example:

```js
const rectangle = new mathematica.Rectangle(259, 878);
console.log(rectangle);
// Rectangle { length: 259, width: 878 }

console.log(rectangle.area);
// 227402

console.log(rectangle.perimeter);
// 2274

console.log(rectangle.diagonal);
// 915.4042822709538
```