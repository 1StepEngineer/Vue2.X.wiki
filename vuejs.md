# VueJs
## 特点
> ### 渐进式框架  

用到以下任一一个模块，直接使用即可，无需全部使用
![avatar](https://mirror198829.github.io/static/vue/view.png)  
> ### 2个核心  
1. 响应式数据绑定： 数据变化 ===> 视图变化
2. 组合的视图组件  
> ### 虚拟DOM  

本质就是JS对象
![avatar](https://mirror198829.github.io/static/vue/compile.png)    
![avatar](https://mirror198829.github.io/static/vue/compile1.png)  
![avatar](https://mirror198829.github.io/static/vue/compile2.png)  
![avatar](https://mirror198829.github.io/static/vue/virDom.png)  
> ### MVVM

![avatar](https://mirror198829.github.io/static/vue/mvvm.png)  
`M`:Model 数据模型  
`V`:View 视图模板  
`VM`:view-Model 视图模型,进行数据监听及dom绑定的操作

## 模板
原生的html:双大括号输出的是文本，不会解析html，必须要用v-html解析
``` javascript
<div>
  <span>{{html}}</span>
</div>

let obj = {
 html:'<h1>标题</h1>'
}
//要写成：
<div>
  <span v-html = “html”></span>
</div>
```
## watch
监控变化：当数据增删改查时都要去做一个操作，即可使用`watch`操作  
``` javascript
watch:{
  //浅监控
  list:function(){
    session.setItem(newLst)
  }
  //深监控
  list:{
    handler:function(){
    session.setItem(newLst)
    },
    deep:true
  }
}
```
## hash切换页面
window有个方法`hashchange`，通过这种方式可以监听hash变化，做对应的操作。思考：vue-router的实现根本原理
``` javascript
function watchHashChange(){
 var hash = window.location.hash
}
window.addEventListener('hashchange',watchHashChange);
```
