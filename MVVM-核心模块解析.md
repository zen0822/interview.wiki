## 图解
![](https://cdn.seosiwei.com/pZNbZyppBmrQWzNBHJwFkxh3pi6KfCWQ.png?imageslim)

### 观察者模式（Observer, Watcher, Dep)

Vue 实现响应式有三个很重要的类，Observer类，Watcher类，Dep类

* Observer 类主要用于给Vue的数据defineProperty增加getter/setter方法，并且在getter/setter中收集依赖或者通知更新
* Watcher 类来用于观察数据（或者表达式）变化然后执行回调函数（其中也有收集依赖的过程），主要用于$watch API和指令上
* Dep 类就是一个可观察对象，可以有不同指令订阅它（它是多播的）

观察者模式,跟发布／订阅模式有点像
但是其实略有不同，发布／订阅模式是由统一的事件分发调度中心，on 则往中心中数组加事件（订阅），emit 则从中心中数组取出事件（发布），发布和订阅以及发布后调度订阅者的操作都是由中心统一完成

但是观察者模式则没有这样的中心，观察者订阅了可观察对象，当可观察对象发布事件，则就直接调度观察者的行为，所以这里观察者和可观察对象其实就产生了一个依赖的关系，这个是发布／订阅模式上没有体现的。

### 如何实现观察者模式呢？

我们先看下面代码，下面代码实现了 Watcher 去订阅 Dep 的过程，Dep 由于是可以被多个 Watcher 所订阅的，所以它拥有着订阅者数组，订阅了它，就把 Watcher 放入数组即可。

```
class Dep {
  constructor () {
    this.subs = []
  }

  notify () {
    const subs = this.subs.slice()

    for (let i = 0; i < subs.length; i++) {
        subs[i].update()
    }
  }

  // 添加 Watcher
  addSub (sub) {
    this.subs.push(sub)
  }
}

class Watcher {
  constructor () {
  }

  update () {
  }
}

let dep = new Dep()
dep.addSub(new Watcher()) // Watcher订阅了依赖
```

#### 我们实现了订阅，那通知发布呢，也就是上面的 notify 在哪里实现呢？

我们到这里就可以联系到数据响应，我们需要的是数据变化去通知更新，那显然是会在 defineProperty 中的 setter 中去实现了，聪明的你应该想到了，我们可以把每一个数据当成一个 Dep 实例，然后 setter 的时候去 notify 就行了，所以我们可以在 defineProperty 中 new Dep()，通过闭包 setter 就可以取到 Dep 实例了

你都把 Dep 实例放里面了，我怎么让我的 Watcher 实例订阅到这个Dep实例呢，Vue在这里实现了精妙的一笔，从get里面做手脚，在 get 中是可以取到这个 Dep 实例的，所以可以在执行 watch(订阅) 操作的时候，执行获取数值，触发 getter 去收集依赖

```
function defineReactive (obj, key, val) {
    const dep = new Dep()
    const property = Object.getOwnPropertyDescriptor(obj, key)

    const getter = property && property.get
    const setter = property && property.set

    let childOb = observe(val)

    Object.defineProperty(obj, key, {
        enumerable: true,
        configurable: true,
        get: function reactiveGetter () {
            const value = getter ? getter.call(obj) : val

            if (Dep.target) {
                dep.depend() // 等价执行 dep.addSub(Dep.target)，在这里收集
            }

            return value
        },
        set: function reactiveSetter (newVal) {
            const value = getter ? getter.call(obj) : val

            if (newVal === value) {
                return
            }

            if (setter) {
                setter.call(obj, newVal)
            } else {
                val = newVal
            }

            dep.notify()
        }
    })
}
```