# Require 发生的故事

## 执行 node 命令行

当我们在命令行中敲下：

```bash
node ./index.js
```

之后，src/node.cc 中的 node::LoadEnvironment 函数会被调用

```c++
// src/node.cc
// ...
void LoadEnvironment(Environment* env) { 
  // ...
  Local<Value> f_value = ExecuteString(env, MainSource(env), script_name);
  // ...
}

static void StartNodeInstance(void* arg) {
  // ...
  {
      Environment::AsyncCallbackScope callback_scope(env);
      LoadEnvironment(env);
  }
  // ...
}

// src/node_javascript.cc
// ...

Local<String> MainSource(Environment* env) {
  return String::NewFromUtf8(
      env->isolate(),
      reinterpret_cast<const char*>(internal_bootstrap_node_native),
      NewStringType::kNormal,
      sizeof(internal_bootstrap_node_native)
  ).ToLocalChecked();
}
```

在该函数内则会接着调用 src/node.js 中的代码，并执行 startup 函数：

```js
// src/node.js
// ...

function startup() {
  // ...
  Module.runMain();
}

// lib/module.js
// ...

Module.runMain = function() {
  // ...
  Module._load(process.argv[1], null, true);
  // ...
};
```

所以，最后会执行到 Module._load(process.argv[1], null, true); 这条语句来加载模块，其实这个 Module._load 在 **require** 函数的代码中也会被调用：

```js
// lib/module.js
// ...

Module.prototype.require = function(path) {
  assert(path, 'missing path');
  assert(typeof path === 'string', 'path must be a string');
  return Module._load(path, this, false);
};
```

所以说，当我们在命令行中敲下 node ./index.js，某种意义上，可以说随后 Node.js 的表现即为立刻进行一次 require ， 即：
```js
require('./index.js')
```

## 路径分析

随后的步骤就是 require 一个普通模块了，让我们继续往下看，Module._load 方法做的第一件事，便是调用内部方法 Module._resolveFilename ，而该内部方法在进行了一些参数预处理后，最终会调用 Module._findPath 方法，来得到需被导入模块的完整路径，让我们从代码中来总结出它的路径分析规则：

```js
// lib/module.js
// ...

Module._findPath = function(request, paths) {
  // 优先取缓存
  var cacheKey = JSON.stringify({request: request, paths: paths});
  if (Module._pathCache[cacheKey]) {
    return Module._pathCache[cacheKey];
  }

  // ...
  for (var i = 0, PL = paths.length; i < PL; i++) {
    if (!trailingSlash) {
      const rc = stat(basePath);
      if (rc === 0) {  // 若是文件.
        filename = toRealPath(basePath);
      } else if (rc === 1) {  // 若是目录
        filename = tryPackage(basePath, exts);
      }

      if (!filename) {
        // 带上 .js .json .node 后缀进行尝试
        filename = tryExtensions(basePath, exts);
      }
    }

    if (!filename) {
      filename = tryPackage(basePath, exts);
    }

    if (!filename) {
      // 尝试 index.js index.json index.node
      filename = tryExtensions(path.resolve(basePath, 'index'), exts);
    }

    if (filename) {
      // ...
      Module._pathCache[cacheKey] = filename;
      return filename;
    }
  }
  return false;
};

function tryPackage(requestPath, exts) {
  var pkg = readPackage(requestPath); // 获取 package.json 中 main 属性的值

  // ...
  return tryFile(filename) || tryExtensions(filename, exts) ||
         tryExtensions(path.resolve(filename, 'index'), exts);
}
```

### 总结分析规则

按顺序判断

#### 如果 X 是内置模块（比如 require('http'）) 

1. 返回该模块。
2. 不再继续执行。 

#### 如果 X 以 "./" 或者 "/" 或者 "../" 开头 

1. 根据 X 所在的父模块，确定 X 的绝对路径。 
2. 将 X 当成文件，依次查找下面文件，只要其中有一个存在，就返回该文件，不再继续执行。 

+ X
+ X.js
+ X.json
+ X.node

3. 将 X 当成目录，依次查找下面文件，只要其中有一个存在，就返回该文件，不再继续执行。 

+ X/package.json（main字段）
+ X/index.js
+ X/index.json
+ X/index.node

#### 如果 X 不带路径 

1. 根据 X 所在的父模块，确定 X 可能的安装目录。 
2. 依次在每个目录中，将 X 当成文件名或目录名加载。 

#### 抛出错误 "not found"

### 例子

当前脚本文件 /home/ry/projects/foo.js 执行了 require('bar') ，这属于上面的第三种情况。Node 内部运行过程如下。

#### 首先，确定 x 的绝对路径可能是下面这些位置，依次搜索每一个目录。

+ /home/ry/projects/node_modules/bar
+ /home/ry/node_modules/bar
+ /home/node_modules/bar
+ /node_modules/bar

#### 搜索时，Node 先将 bar 当成文件名，依次尝试加载下面这些文件，只要有一个成功就返回。

1. bar
2. bar.js
3. bar.json
4. bar.node

#### 如果都不成功，说明 bar 可能是目录名，于是依次尝试加载下面这些文件。

1. bar/package.json（main字段）
2. bar/index.js
3. bar/index.json
4. bar/index.node

#### 如果在所有目录中，都无法找到 bar 对应的文件或目录，就抛出一个错误。
