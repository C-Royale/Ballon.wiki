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
[babel-plugin-component](https://github.com/ElementUI/babel-plugin-component) 可以帮助我们将 `import { Badge } from 'ballon'` 转换为 `var badge = require('ballon/dist/button')` 这种形式。这样就达到了真正的按需加载的目的。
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
      "style": false // 暂不支持样式按需加载
    }
  ]]]
}
```
未来会支持组件及组件样式的按需加载，如:
```js
import { DatePicker } from 'ballon'
// 等同于
import DatePicker from 'ballon/dist/date-picker';  // 加载 JS
import 'ballon/dist/styles/date-picker.css';        // 加载 CSS

```