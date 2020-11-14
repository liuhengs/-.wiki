## 1、读程序写出输出结果。
```
const promise = new Promise((resolve, reject) => {
  console.log(1)
  resolve()
  console.log(2)
})

promise.then(() => {
  console.log(3)
})
console.log(4)
```
输出结果是：
```
1
2
4
3
```
### 问题：Promise 构造函数是同步执行还是异步执行，那么 then 方法呢？（检查es6 promise 掌握）
* promise构造函数是同步执行的，then方法是异步执行的。
* Promise new的时候会立即执行里面的代码：then是微任务，会在本次任务执行完的时候执行；setTimeout是宏任务，会在下次任务执行的时候执行

## 2.this指向的阅读题
```
var a = {
    name: 'A',
    fn: function () {
        console.log(this.name)
    }
}
a.fn()  // this === a
a.fn.call({name: 'B'})  // this === {name: 'B'}
var fn1 = a.fn
fn1()  // this === window
//输出如下
A
B
  //这个是空字符串
```
## 3. 作用域、变量提升、原型、构造函数阅读题
```
function Foo() {
    getName = function () { console.log(1); };
    return this;
}
Foo.getName = function () { console.log(2);};
Foo.prototype.getName = function () { console.log(3);};
var getName = function () { console.log(4);};
function getName() { console.log(5);}

Foo.getName();        
getName();  
Foo().getName();          
getName();               
new Foo.getName();        
new Foo().getName();      
new ((new Foo()).getName)();
```
输出：
```
2
4
1
1
2
3
3
```
解释：
* Foo.getName();             输出2 ，
* getName();                 因为function getName(){alert(5)}声明在最上面，执行时结果被覆盖掉所以输出4  
* Foo().getName();           Foo()返回的是window,Foo()执行的时候要找getName变量，找到外面的变量getName，被重新赋值为内部的function(){console.log(1)}所以弹出1  
* getName();                 getName被上一步赋值为1,所以此处输出1  
* new Foo.getName();         new (Foo.getName)()输出2  
* new Foo().getName();      (new Foo()).getName();new Foo()执行后返回的实例上没有getName属性,去原型上找输出3  
* new new Foo().getName();   new ((new Foo()).getName)();先初始化Foo的实例化对象，然后将其原型上的getName函数作为构造函数再次new，故最终结果为3  

## 4.什么是防抖,尝试写一个防抖
防抖:指触发事件后在 n 秒内函数只能执行一次，如果在 n 秒内又触发了事件， 则会重新计算函数执行时间。
```
var box = document.querySelector('.box');
var testDebounce = debounce(move,1000);
box.onmousemove = testDebounce;

function move(ev){
  this.innerHTML = ev.clientX;
}

function debounce(fn,wait){
  let timmer = null;
  return function(){
    var args = arguments;
    var now = !timmer;
    timmer && clearTimeout(timmer);
    timmer = setTimeout(()=>{
      timmer = null;
    },wait);
    if(now){
      fn.apply(this,args);
    }
  }
}
```