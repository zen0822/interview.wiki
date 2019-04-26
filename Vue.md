## MVVM 核心源码解析
![](https://cdn.seosiwei.com/pZNbZyppBmrQWzNBHJwFkxh3pi6KfCWQ.png?imageslim)

### Dep 模块

```
class Dep{
    constructor () {
        // 存放所有的监听watcher
        this.subs = []
    }
 
    //添加一个观察者对象
    addSub (Watcher) {
        this.subs.push(Watcher)
    }
 
    //依赖收集
    depend () {
        //Dep.target 作用只有需要的才会收集依赖
        if (Dep.target) {
          Dep.target.addDep(this)
        }
    }
 
    // 调用依赖收集的Watcher更新
    notify () {
        const subs = this.subs.slice()
        for (let i = 0, l = subs.length; i < l; i++) {
          subs[i].update()
        }
    }
}
 
// 为Dep.target 赋值
function pushTarget (Watcher) {
  Dep.target = Watcher
}
```

### Watcher 模块


### Observe 模块
