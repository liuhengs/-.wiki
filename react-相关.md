## 1、如果用过vue，说说react与vue的区别。
> * 监听数据原理不同：vue getter/setter及函数劫持（观察者模式）;react:比较引用方式（diff）
> * 数据流不同：vue 支持双向绑定：dom和组件（数据）之间、父子组件之间（vue2.x 以后不再支持父子双向绑定）  
>              react 提倡单向数据流
> * 渲染方式不一样： vue: 推荐template定义组件：类似html的模板；react: jsx(主要方式，并非必须)
> * 其他（言之有理，见仁见智的东西）

## 2、写 React / Vue 项目时为什么要在列表组件中写 key，其作用是什么？
要点：更新时候，diff的更快
原理：vue和react都是采用diff算法来对比新旧虚拟节点，从而更新节点。
* 在交叉对比中，当新节点跟旧节点头尾交叉对比没有结果时，会根据新节点的key去对比旧节点数组中的key，从而找到相应旧节点（这里对应的是一个key => index 的map映射）。如果没找到就认为是一个新增节点。
* 而如果没有key，那么就会采用遍历查找的方式去找到对应的旧节点。一种一个map映射，另一种是遍历查找。相比而言。map映射的速度更快。

## 3、React 中 setState 什么时候是同步的，什么时候是异步的？
在React中，如果是由React引发的事件处理（比如通过onClick引发的事件处理），调用setState不会同步更新this.state，除此之外的setState调用会同步执行this.state。所谓“除此之外”，指的是绕过React通过addEventListener直接添加的事件处理函数，还有通过setTimeout/setInterval产生的异步调用。

原因：在React的setState函数实现中，会根据一个变量isBatchingUpdates判断是直接更新this.state还是放到队列中回头再说，而isBatchingUpdates默认是false，也就表示setState会同步更新this.state，但是，有一个函数batchedUpdates，这个函数会把isBatchingUpdates修改为true，而当React在调用事件处理函数之前就会调用这个batchedUpdates，造成的后果，就是由React控制的事件处理过程setState不会同步更新this.state。

## 4、虚拟dom的好处？
虚拟dom相当于在js和真实dom中间加了一个缓存，利用dom diff算法避免了没有必要的dom操作，从而提高性能。

### 第二问：虚拟dom一定比直接操作dom快么？
并不是。虚拟dom比直接操作dom 还多了一个步骤：diff差异。所以速度还会慢于直接操作dom。
之所以性能好，是要谈及dom结构的复杂程度。如今页面的dom结构复杂，通过diff来减少dom操作，以达到比 直接“多次、频繁”操作dom 更快的效果。
 
具体实现步骤如何的：
> 1. 用 JavaScript 对象结构表示 DOM 树的结构；然后用这个树构建一个真正的 DOM 树，插到文档当中  
> 2. 当状态变更的时候，重新构造一棵新的对象树。然后用新的树和旧的树进行比较，记录两棵树差异  
> 3. 把2所记录的差异应用到步骤1所构建的真正的DOM树上，视图就更新了。  

5、读代码
```
class Example extends React.Component {
  constructor() {
    super();
    this.state = {
      val: 0
    };
  }
  
  componentDidMount() {
    this.setState({val: this.state.val + 1});
    console.log(this.state.val);    // 第 1 次 log

    this.setState({val: this.state.val + 1});
    console.log(this.state.val);    // 第 2 次 log

    setTimeout(() => {
      this.setState({val: this.state.val + 1});
      console.log(this.state.val);  // 第 3 次 log

      this.setState({val: this.state.val + 1});
      console.log(this.state.val);  // 第 4 次 log
    }, 0);
  }

  render() {
    return null;
  }
};
```
> 1、第一次和第二次都是在 react 自身生命周期内，触发时 isBatchingUpdates 为 true，所以并不会直接执行更新 state，而是加入了 dirtyComponents，所以打印时获取的都是更新前的状态 0。  
> 2、两次 setState 时，获取到 this.state.val 都是 0，所以执行时都是将 0 设置成 1，在 react 内部会被合并掉，只执行一次。设置完成后 state.val 值为 1。  
> 3、setTimeout 中的代码，触发时 isBatchingUpdates 为 false，所以能够直接进行更新，所以连着输出 2，3。  

输出： 0 0 2 3