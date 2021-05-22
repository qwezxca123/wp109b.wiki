# 第十二週
## [上課網頁](https://www.w3schools.com/js/default.asp)
## 瀏覽器物件模型 ( Browser Object Model ; BOM )
## window
<pre>
window.innerHeight 瀏覽器內緣高度
window.innerWidth 瀏覽器內緣寬度
window.open() 開新視窗，()內可放網址
window.close() 關掉視窗，只能關閉由JS自己打開的
window.moveTo() 移動視窗，只能移動由JS自己打開的
window.resizeTo() 重設視窗大小，只能設定由JS自己打開的
</pre>
<pre>
取得網頁長寬用↓
document.documentElement.clientHeight
document.documentElement.clientWidth
or
document.body.clientHeight
document.body.clientWidth
</pre>
## screen
<pre>
常用
screen.width
screen.height
screen.availWidth
screen.availHeight
screen.colorDepth
screen.pixelDepth
</pre>