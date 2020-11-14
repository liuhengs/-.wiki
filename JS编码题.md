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
