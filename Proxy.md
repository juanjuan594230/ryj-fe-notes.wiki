### TypeError: 'set' on proxy: trap returned falsish for property 'age'

执行赋值操作的时候，报错 TypeError: 'set' on proxy: trap returned falsish for property 'age'
```
'use strict';

const target = {
    name: 'renyujuan',
    age: 28
}

const handler = {
    get (target, key) {
        return target[key];
    },
    set (target, key, value) {
        target[key] = value;
        // return true;
    }
}
const proxy = new Proxy(target, handler);

console.log(proxy.name);
proxy.age = 18;
console.log(proxy.age);
```
排查之后，了解了是因为 `use strict` 声明的原因，去掉之后，可正常工作。
假如不想去掉，`set` 操作需要返回一个布尔值，才能正常运行。

#### 原因
[https://github.com/GoogleChrome/proxy-polyfill/issues/20](https://github.com/GoogleChrome/proxy-polyfill/issues/20)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy/handler/set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy/handler/set)