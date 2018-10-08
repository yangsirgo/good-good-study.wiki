## v-model是什么？怎么使用？ vue中标签怎么绑定事件？
可以实现双向绑定，绑定事件 `<input @click='clickLog()'>`

## 什么是RESTful API？
是一个api的标准,RESTful可以通过一套统一的接口为 Web，iOS和Android提供服务

## 说出至少4种vue当中的指令和它的用法？
v-if：判断是否隐藏；v-for：数据循环出来；v-bind:class：绑定一个属性；v-model：实现双向绑定

## Vue的双向数据绑定原理是什么？

vue.js 是采用数据劫持结合发布者-订阅者模式的方式，通过Object.defineProperty()来劫持各个属性的setter，getter，在数据变动时发布消息给订阅者，触发相应的监听回调。
具体步骤：
1. 需要观察的数据对象进行遍历，包括子属性对象的属性，通过Object.defineProperty方法增加setter 和 getter 方法，这样的话给修改属性的值就会触发setter方法的回调函数。
2. 