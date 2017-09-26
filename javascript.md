## Javascript
* interpreter 언어. 
  * 장점: 컴파일 없이 한줄 한줄 처리 되어서 수정, 확인이 편리하다.  
  * 단점: 컴파일 언어보다 실행속도가 느리다.  

## Node.js
* 참고 url: https://opentutorials.org/course/2136/11850  
* Chrome V8 Javascript engine 으로 빌드된 Javascript 런타임.  
* Javascript 런타임(프로그램이 실행되고 있는 때 존재하는 곳, 프로그래밍 언어가 구동되는 환경), 오픈소스 라이브러리  
  * 예전에는 자바스크립트 런타임이 브라우저만 있었다.  
  * Node.js 는 REPL(Read, Eval, Print, Loop)를 통해서 런타임 제공  
    * Read: 유저의 입력 값을 받아서 메모리에 저장  
    * Eval: 입력 값의 평가, 실행  
    * Print: Eval로 인해 반환된 값을 출력  
    * Loop: 1~3을 반복  
* 이벤트 기반, 논 블로킹 I/O 모델을 사용해 가별고 호율적(single thread, async I/O)  
  * single thread: 하나의 request를 받으면 처리 후 file I/O, network 처리 등이 있을 경우  
    I/O 요청을 보내 놓고 작업 하다가 I/O 요청이 끝나면 이벤트를 받아서 처리하여 고성능. 
* javascript 에서 서버를 개발할 수 있다던데?  

### 장점
* V8 엔진 사용으로 성능(속도) 좋다.  
* javascript 사용 가능  

### 단점
* single thread 로 하나의 작업 자체가 시간이 오래 걸리면 전체 시스템에 영향을 줄 수 있다.  
* 하나의 쓰레드는 하나의 물리적 코어밖에 사용하지 못해서 여러 코어가 있어도 성능이 좋아지지 않아서 별도 모듈인 cluster 같은 하나의 서버에서. 
  여러 노드 프로세스를 사용할 수 있도록 셋팅이 필요하다.  
* 결과적으로 개발시 장점이 많으나, 운영시 여러 추가적인 셋팅으로 챙겨야 할 것들이 많다.

## Reg
### email
* http://emailregex.com/  
* (?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])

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