# 第九週(Javascript 字典及物件)

## function 注意
函數中"陣列"會直接被改變 例:
```js
function modify(num, array) {
  num = num + 1;
  array[0] = array[0] + 1;    
}

var n=3, a=[3,2,1];

modify(n, a);

console.log("n=", n, " a=", a);
```
結果:
```
n= 3  a= [ 4, 2, 1 ]
```

## 字典
```js
var dic = {'蘋果' : 'apple','糖果' : 'candy'}

console.log(dic.蘋果)

console.log(dic['糖果'])
```
```
apple
candy
```

## deno.args()
將字串以" "為斷點，放入陣列

## 下禮拜教物件導向!