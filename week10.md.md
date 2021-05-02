# 第十週(Js物件與類別)

## [架網站](https://www.mdeditor.tw/pl/phb2/zh-tw)
## [浮點數](http://blog.dcview.com/article.php?a=VmhQNVY%2BCzo%3D)
## Math.abs(a-b) 取a-b絕對值
## class 物件
```js
class Circle {           /* 設定一類物件:圓 */
  constructor(r) {       /* 建構時使用 var C = new Circle(數字);數字將被放到變數r */
    this.r = r           /* 令此物件的r屬性為上行提到的變數r */
  }
  setRadius(r) {         /* 在圓下新增"設定半徑"指令，使用 C.setRadius(數字);數字將放到變數r */
    this.r = r           /* 令此物件r屬性為變數r */
    return this          /* 回傳了此物件，也就是 C.setRadius(r)等同於更改後的C，可直接 . 後接續指令 */
  }
  area() {               /* 定義Circle物件含式area() */
    return 3.14*this.r*this.r;
  }
}
```
注意在js中，另陣列b = 陣列a，陣列b改變，a也會同步，反之亦然。

## 繼承(extends)
```js
class A
{
}
class B extends A (B為A的子類別)
{
}
```
## 物件(object)中函式(function)稱方法(method)
## super()
放在建構函式中，等同於代入母類建構函式()中  //  大概，至少看起來是這樣