### Pure Functions and Constants

Pure functions should be able to run in complete isolation of the rest of the program. Below is an example of a function with no side-effects but is not pure.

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

* Line 8: We use a reference to `addTwo()` without any second thought as to referring to something outside of `addAnother()` makes it any less pure. However, `z` immediately catches our attention and we are quick to reach the conclusion that because addAnother references a variable outside of its scope this makes it impure. In fact we can argue that addAnother is pure because `z` is constant. Although it is created via the `var` keyword it's value is never re-assigned. This however is not obvious, at a glance, to the reader. The reader has to read our program from lines 1 to 8 in order to come to the conclusion that `z` is in fact constant. To understand line 8, mental execution of all previous lines of code is necessary.

### Reducing Surface Area

```js
1	function addAnother(z) {
2		return function addTwo(x,y) {
3			return x + y + z;
4		}
5	}
6
7	addAnother(1)(20,11);
```

In this case `lines 1.5` and `lines 2.5` are the only lines we need to be concerned about if we are to worry about with respect the assignment of `z`. In the previous program there were possibly 11 lines where `z` could have been re-assigned.


### Extracting Impurities

```js
	function addComment(userID, comment) {
		var record = {
			id: uniqueID(), // first side effect
			userID,
			text: comment,
		};

		var elem = buildCommentElement(record);
		commentsList.appendChild(elemnt); // second side effect
	}

	addComment(42, "first comment")
```

```js 
	function newComment(userID, commentID, comment) {
		var record = {
      id: commentID,
      userID,
      text: comment,
    };

		return buildCommentElement(record);
	}

	var commentID = uniqueID(); // first side effect extracted
	var elem = newComment(42, commentID, "First Comment")

	commentsList.appendChild(elem); // second side effect extracted
```

We don't get rid of side effects entirely however we extract out impurities wherever possible.