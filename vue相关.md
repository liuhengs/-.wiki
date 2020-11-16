1. vue的生命周期说一下？
 * beforeCreate、created、beforeMount、mounted、beforeUpdate、updated、beforeDestroy、destroyed 这几个钩子函数 
   对应中文创建（前后）=>挂载（前后）=>更新（前后）=>销毁（前后），
 * 如果能（大致）画出vue官方文档中的流程图就更好了 链接：[vue 生命周期图示](https://cn.vuejs.org/v2/guide/instance.html#%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%9B%BE%E7%A4%BA)
2. vue的双向绑定如何实现的？
 * Vue 则采用的是数据劫持与发布订阅相结合的方式实现双向绑定，数据劫持主要通过 Object.defineProperty 来实现。

