## Plugins

箭头函数已经被转成常规函数了。Babel 的转换的核心其实就是 plugin，按照配置文件里 plugins 配置的顺序执行。类似函数式编程中的 compose，假设我们有如下配置

```js
module.exports = {
  plugins: [
    'plugina',
    'pluginb',
    'pluginc',
  ],
};
```

转换的逻辑相当于执行了

```js
pluginc(pluginb(plugina(source)));
```

## Presets
Presets 就是 plugin 的默认集合。官方提供的 presets 中最重要的就是 env，默认已经包含了官方列举的 plugin 中的 ES3、ES5、ES2015~ES2021、Modules 等 plugin 集合。