# 第四週
## 組合器
```html
<style>
div   p {} /* 選擇div之下的p，不論中間是否有其他元素 */
div > p {} /* 選擇div的子元素p，孫子不算 */
div + p {} /* 選擇在div之後的p，無上下關係 */
div ~ p {} /* 選擇在div之後與div同級的p */
</style>
```
## 溢出
overflow: <br>
visible - 可見(預設)<br>
hidden - 隱藏、不可見<br>
scroll - 添加了滾動條以查看其餘內容<br>
auto- 類似scroll，但僅在必要時添加滾動條<br>
補充:還有屬性 overflow-x 及 overflow-y ，分別決定橫向超出及縱向超出時的處理方式

## 浮動
float:<br>
left -元素浮動到其容器的左側<br>
right -元素浮動在其容器的右側<br>
none-元素不會浮動（將顯示在文本中剛出現的位置）。這是默認值<br>
inherit -元素繼承其父級的float值<br>
補充 : div本來是上下堆疊，用了左右浮動後變左右堆疊<br><br>
clear:<br>
none - 允許兩面都浮動。這是默認值<br>
left - 左側不允許有浮動元素<br>
right - 右側不允許有浮動元素<br>
both - 左側或右側均不允許使用浮動元素<br>
inherit - 元素繼承其父元素的清除值<br><br>

* clearfix
```html
.clearfix {
  overflow: auto;
} /* 擁有屬性class="clearfix"的元素若內容超出則自動適應，有看到滾動條的風險! */
```
## inline、inline-block 與 block 區別
```html
<span style = "display:inline;"> abc </span> /* 在行中 */
<span style = "display:block;"> abc </span> /* 獨立，單獨佔據橫排 */
<span style = "display:inline-block;"> abc </span> /* 塊狀，在行中佔據位置(設置寬度更清楚) */
```
## Anchor Pseudo-classes(偽類)(下方html來自week3.md)
```html
<style>
/* 沒點過的連結 */
a:link {
  color: red;
}

/* 點過的連結 */
a:visited {
  color: green;
}

/* 游標在上時 */
a:hover {
  color: hotpink;
}

/* 點選時 */
a:active {
  color: blue;
}
</style>
```
其中hover可用在其他元素，如div上。<br>
補充:hover需在link、visited後，active需在hover後。
```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  display: none;
  background-color: yellow;
  padding: 20px;
}

div:hover p {
  display: block;
}
</style>
</head>
<body>

<div>Hover over me to show the p element
  <p>Tada! Here I am!</p>
</div>

</body>
</html>
```
hover的應用。
* :first-child 選擇第一個元素。
```html
p:first-child {} /* 文本中第一個<p> */
p i:first-child {} /* 每個<p>後第一個<i> */
```
* :lang() 選擇語言為()中的元素。()內不需雙引號。
## Pseudo-elements(偽元素)
* ::first-line 選擇第一行
* ::first-letter 選擇第一個字母
* ::before 搭配content:在元素前插入元素
## 屬性選擇器
```html
a[target] {
  background-color: yellow;
} /* 將擁有target屬性的元素，背景色轉為黃色。 */

a[target="_blank"] {
  background-color: yellow;
} /* 將target屬性為_blank的元素，背景色轉為黃色。 */
```
## 圓角
```html
border-radius: 25px;
```

## 過渡
```html
transition: width 2s, height 4s; /* 若此元素寬度變化，則用兩秒完成，高度則用4秒 */
transition-delay: 1s; /* 元素屬性變化延遲一秒 */
```
## 過渡-變化曲線
transition-timing-function:<br>
ease - 指定一個過渡效果，從慢開始，然後是快速，然後是緩慢地結束（這是默認設置）<br>
linear - 等速<br>
ease-in - 開始較慢<br>
ease-out - 結尾較慢<br>
ease-in-out - 指定過渡效果，起點和終點較慢<br>
cubic-bezier(n,n,n,n) - 讓您在三次貝塞爾曲線函數中定義自己的值<br>
* 實測 ease 開頭較 ease-in-out 快