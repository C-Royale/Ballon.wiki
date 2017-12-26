## 设计思路
目前大型 UI 组件库都会提供按需引入的功能。原因是用户可能只会用到组件库中个别的组件，如果整体引入的话会造成浪费。

### 实现
首先我们会想到下边的代码:

```js
import { Badge } from 'ballon'
...
Vue.component(Badge.name, Badge)
/* 或
 * Vue.use(Badge)
*/
```
> `import { Badge } from 'ballon'` 实际并不会起到减小代码体积的作用
>
那么如何让上述代码起到真正按需加载、减少代码冗余的效果呢?
#### babel-plugin-component 插件
[babel-plugin-component](https://github.com/ElementUI/babel-plugin-component) 可以帮助我们将 `import { Badge } from 'ballon'` 转换为 `var badge = require('ballon/dist/ballon')` 这种形式。这样就达到了真正的按需加载的目的。
> npm install babel-plugin-component --save-dev
>
修改 .babelrc 文件:
```js
{
  "presets": [
    ["env", {
      "modules": false
    }],
    "stage-2"
  ],
  "plugins": ["transform-runtime", ["component", [
    {
      "libraryName": "ballon",
      "libDir": "dist",
      "styleLibrary": {
        "name": "styles",
        "base": false
      }
    }
  ]]]
}
```
组件及组件样式的按需加载，如:
```js
import { DatePicker } from 'ballon'
// 等同于
import DatePicker from 'ballon/dist/date-picker';  // 加载 JS
import 'ballon/dist/styles/date-picker.css';        // 加载 CSS

```

### Webpack
如果要符合上述的加载路径，webpack 打包的入口文件就得是一个数组，其中包含各个组件的 bundle 文件。
>
webpack 配置文件:
```js
let webpackConfig = {
  entry: Components,
  externals: externals,
  output: {
    path: config.dist.assetsRoot,
    filename: '[name].js',
    libraryTarget: 'commonjs2',
  },
  resolve: baseWebpackConfig.resolve,
  module: {
    rules: rules
  }
}
```
其中 `entry: Components` 中的 `Components` 为 components.json 文件中的内容：
```js
{
  "badge": "./packages/badge/index.js"
  ...
}
```
这样各组件就根据 webpackConfig 配置文件打包到 dist 目录下:
```shell
dist
├── locale
├── mixins
├── styles
├── badge.js // badge 组件
├── ballon.min.js
└── ballon.min.js.gz
```
这样 `import { Badge } from 'ballon'` 就可以找到对应的  `ballon/dist/badge.js` 组件了。