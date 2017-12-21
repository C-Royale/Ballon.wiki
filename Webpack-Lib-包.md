## 创建 Library
webpack 除了打包应用程序外，还支持打包 js 的 library

### 设计思路
由于是 library，所以需要考虑到该 lib 支持多种导入方式。
#### 目前常见的使用方式有:
```js
// ES2015 模块引入
import Ballon from 'ballon'

// CommonJS 模块引入
var Ballon = require('ballon')

// AMD 模块引入

// script 标签引入
<script src="https://xxx.com/ballon"></script>
<script>
  // ...
  // 全局变量
  ballon.xxx(yyy)
  // ...
</script>
```
#### 配置 webpack 的 externals
由于 library 的包对大小有严格要求，某些外部的依赖如果不剔除掉会导致 lib 的包过大。所以将这些依赖让使用 library 的用户去控制。这里由于是 Vue 组件库，所以不需要将 Vue 打包进 lib 中。

```javascript
exports.vue = {
  root: 'Vue',
  commonjs: 'vue',
  commonjs2: 'vue',
  amd: 'vue'
}
```
> 需将 webpack 的 externals 配置为 `exports.vue`。这意味着你的 library 需要一个名为 vue 的依赖，这个依赖在用户的环境中必须存在且可用
>
> 这里注意，使用 <script> 标签导入 Vue 时 Vue 导入的变量是 “window.Vue” 而不是 “window.vue”