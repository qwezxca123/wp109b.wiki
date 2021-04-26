# 第八週(Javascript)
## for
```js
var a=[1,3,5,7,9]

for(i in a)
{
    console.log(i)
}
/* 0,1,2,3,4 */

for(i of a)
{
    console.log(i)
}
/* 1,3,5,7,9 */
```
## 字串操作
```js
var a=[],d

a.substr(b,c) /* 傳回a[b]~a[b+c]，即自b起，傳回c個 */

a.substring(b,c) /* 傳回a[b]~a[c] */

a.toUpperCase() /* 將a轉為大寫回傳 */

a.toLowerCase() /* 將a轉回小寫回傳 */

a.trim() /* 去除空白(" ") */

a.concat(d) /* 傳回a連接d，即a+d */

a.charAt(d) /* 取出a[d] */

a.charCodeAt(d) /* 取出a[d]的unicode碼 */

a.slice(d) /* 傳回a[d]後內容，含a[d] */
```