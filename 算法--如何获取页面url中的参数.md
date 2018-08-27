题目描述：给定一个参数key， 从当前的url中找出该参数对应的值

思路一：使用字符串的操作方法完成

1. 首先求出该参数在path中的起始位置start，若为-1，return；否则接下一步。
2. 找到起始位置之后，再找到该参数的结束位置end
3. 根据start和[key=]的长度，求出value值的起始位置valueStart
4. 最后根据valueStart和end，截取字符串，即位对应的值。

<font color="#42b983">代码实现>>></font>

```
function getParamVal(key) {
    let val;
    // a=1&b=2&c=3
    const queryString = window.location.search.slice(1);
    const keyIndex = queryString.indexOf(key + '=');
    if (!queryString || keyIndex === -1) {
        return val;
    }
    const len = (key + '=').length;
    const startIndex = keyIndex + len;
    const endIndex = queryString.indexOf('&', startIndex);
    if (endIndex !== -1) {
        val = queryString.slice(startIndex, endIndex);
    } else {
        val = queryString.slice(startIndex);
    }
    return val;
}
```
<font color="#42b983">代码实现过程注意点 >>></font>

1. window.location和document.location访问的是统一对象
2. window.location.search得到的是带？的参数字符串

<font color="#42b983">需要复习或者学习的点 >>></font>

1. 复习window.location对象
2. 字符串slice()、substring()、substr()区别
3. indexOf()、lastIndexOf()
4. slice(start)表示从start处到末尾，那么slice(start, -1)呢？

<font color="#f66">关于第2点 >>></font>

* 当只有一个参数的时候，并且这个参数为正常值：

三者行为相同；

* 当有两个参数的时候，并且两个参数均为正常值：

slice()  substring() 行为相同，返回从start到end之间的字符串，不包含end

substr() 第二个参数则表示的是返回字符串的个数

* 当取值不正常，如负值 | 超出字符串长度的值

```
// 负值 slice(-1 + 5) substr(-1 + 5) substring(0)
const str = 'hello';
const sub1 = str.slice(-1); // o
const sub2 = str.substr(-1); // o
const sub3 = str.substring(-1); // hello
```
slice()会给负值的参数，加上字符串本身的长度，再运算；

substr()会将第一个负值参数，加上字符串的长度，第二个参数转化为0，再运算；

substring()会将负值的参数，转为0


```
// 超出字符串长度，会返回空
```

<font color="#f66">关于第3点 >>></font>

`indexOf()`、`lastIndexOf()`查找子字符串在字符串中的位置。

基本用法就就不说了。这里有一个以前没有注意到的点：

可以传入第二个参数，代表搜寻的起始位置。


<font color="#f66">关于第4点 >>></font>

slice总是会将传入的负值与调用它的字符串的长度相加，第一个参数、第二个参数都一样。

`str.slice(start, -1)`: 相当于`str.slice(start, (str.length + -1))`

```
const str = "abcde"
console.log(str.slice(1)) // bcde
// 相当于 slice(1, 4)
console.log(str.slice(1, -1)) // bcd 
```

思路二：正则表达式

正则表达式经常用来获取URL中的参数值。

```
function getVal(key) {
    const queryString = window.location.search.slice(1);
    const str = '(^|&)' + key + '=([^&]*)(&|$)';
    const exp = new RegExp(str, 'i');
    const r = queryString.match(exp);
    if (r) {
        return r[2]; 
    }
    return undefined;
}
```

<font color="#42b983">代码实现过程注意点 >>></font>

* str.match(exp)

如果字符串匹配到了表达式，会返回一个数组。数组的第一项是匹配到的完整的字符串，之后的项是在正则表达式中用()捕获的结果；

如果没有匹配到，则返回null

* [^abc]

正则表达式中，^放在[]中表示不包含，如[^abc]表示除了abc外的任意字符。
