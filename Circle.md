# Circle 

Description: creates a circle object

```js
Mathematica.Circle(input [, type])
```
| parameters |        description       |
|:----------:|:------------------------:|
|    input   |  the radius or diameter  |
|    type    | specifies the input type |

Methods: 

- getters
  - area = the area of the circle
  - circumference = the circumference

Returns:

```
Circle { radius: radius, diameter: diameter }
```

Example:

```js
const circle = new mathematica.Circle(10, 10);
console.log(circle)
// expected: Circle { radius: 10, diameter: 20 }

console.log(circle.area);
// expected: 314.1592653589793

console.log(circle.circumference);
// expected: 62.83185307179586
```