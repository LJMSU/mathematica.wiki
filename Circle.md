# Circle 

Description: creates a circle object

```js
Mathematica.Circle(input [, type])
```
| parameters |        description       |                 value                |  default  |
|:----------:|:------------------------:|:------------------------------------:|:---------:|
|    input   |  the radius or diameter  |                number                | undefined |
|    type    | specifies the input type | string 'r'/'radius' & 'd'/'diameter' |    'r'    |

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
const circle = new mathematica.Circle(10);
console.log(circle)
// expected: Circle { radius: 10, diameter: 20 }

console.log(circle.area);
// expected: 314.1592653589793

console.log(circle.circumference);
// expected: 62.83185307179586
```