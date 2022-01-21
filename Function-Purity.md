```js
1  var z =  1;
2
3  function addTwo(x,y) {
4	return x + y;
5  }
6
7  function addAnother(x,y) {
8	return addTwo(x,y) + z;
9  }
10
11 addAnother(20,21) // 42

```