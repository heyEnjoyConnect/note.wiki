## call, apply, bind
```
// example1
var a = function(x) { return x; };
a(1);
a.call(null, 1);
a.call(null, [1]);

// example2
var obj = {
  str = 'text',
  func = function() { return this.str; };
};

var obj2 = {
  str = 'text2'
};

obj.func();  // text
obj.func.call(obj2);  // text2

// example3
function func() {return arguments;}
func(1, 'string', true);  // [1, 'string', true] => It's not array. Looks like array

function func2() {return arguments.join();} // Uncaught TypeError: arguments.join is not a function

function func3() {return Array.prototype.join.call(arguments);}
func3(1, 'string', true);  // 1,string,true

// example4
var obj = {
  str = 'text',
  func = function() { return this.str; };
};

var obj2 = {
  str = 'text2'
};

var test = obj.func.bind(obj2);
test();  // text2
```

## array method
```
// join()
var a = [1,2,3,4,5];
a.join();  // result type string: 1,2,3,4,5
a.join('==');  // 1==2==3==4==5
```

```
// reverse()
var a = [1,2,3,4,5];
a.reverse();  // [5,4,3,2,1]
```

```
// sort()
var a = [10,1,2,3,4,5];
a.sort();  // Ascending order: [1,10,2,3,4,5]
a.sort(function(a,b){return a-b;});  // If it is smaller than 0: [1,2,3,4,5,10]
```

```
// concat(): Keep Existing Array
var a = [1,2,3,4,5];
a.concat(4,5);  // [1,2,3,4,5,4,5]
```

```
// slice(): Keep Existing Array
var a = [1,2,3,4,5];
a.slice(3);  // [4,5]
a.slice(-3,-1);  // [3,4]
```

```
// splice(): Don't Keep Existing Array
var a = [1,2,3,4,5];
a.splice(0,3);  // [4,5]
a.splice(1,1);  // [5]
```

```
// push(), pop(), unshift(), shift(): Don't Keep Existing Array
var a = [];
a.push(1,2);  // [1, 2]
a.pop();  // [1]
a.push(3);  // [1, 3]
a.shift();  // [3]
a.unshift(333);  // [333, 3]
```

```
// forEach()
var a = [1,2,3,4,5];
var sum = 0;
a.forEach(function(value){sum += value});  // 15

var a = [1,2,3,4,5];
a.forEach(function(value, index, arr){arr[index] = value + 1});  // [2,3,4,5,6]
```

```
// map()
var a = [1,2,3];
var b = a.map(function(x){return x*x});  // [1,4,9]
```

```
// filter()
var a = [1,2,3,4,5];
a.filter(function(x){return x<3});  // [1,2]
```

```
// every(), some()
var a = [1,2,3,4,5];
a.every(function(x){return x<6;});  // true
a.some(function(x){return x<3;});  // true
```



## for of loop
[Example](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/for...of)


```
// normal
for(var i = 0; i < array.length; i++) {}

// forEach
// not working break; and return;
array.forEach(function(value) {});

// forEach2
function result(value, index) {
  console.log('value:'+value);
  console.log('index:'+index);
}

var arr = ['aa','bb','cc'];

arr.forEach(result);
// value:aa
// index:0
// value:bb
// index:1
// value:cc
// index:2

// for in
// value i is not number. It's return string
// for object key tour, Not suitable for array use
for(var i in array) {}

// for of
// It can use break; and return;
// It can tour array's data
// It can control String and Unicode array
// It can control Map, Set object
for(var i of array) {}
```

```
// return array
obj = {
    "1" : "a",
    "2" : "b"
};
object.keys(obj);

// set object
// It's good for remove overlap
var WORDS = new Set(words);
for(var i of WORDS) {}

// set2
let iterable = new Set([1, 1, 2, 2, 3, 3]);

for (let value of iterable) {
  console.log(value);
}
// 1
// 2
// 3

// map object
// It can get each key, value
var BOOKS = new Map(books);
for(var [key, value] of BOOKS) {}
```