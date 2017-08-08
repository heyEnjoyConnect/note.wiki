## for of loop


```
// normal
for(var i = 0; i < array.length; i++) {}

// forEach
// not working break; and return;
array.forEach(function(value) {});

// for in
// value i is not number. It's return string
// for object key tour, Not suitable for array use
for(var i in array) {}
```