## 设计思路
目前大型 UI 组件库都会提供按需引入的功能。原因是用户可能只会用到组件库中个别的组件，如果整体引入的话会造成浪费。

### 实现

```js
import { Badge } from 'ballon'
...
Vue.component(Badge.name, Badge)
/* 或
 * Vue.use(Badge)
*/
```
