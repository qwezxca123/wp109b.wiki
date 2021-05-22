# 第十二週
## [上課網頁](https://www.w3schools.com/js/default.asp)
## 瀏覽器物件模型 ( Browser Object Model ; BOM )
## window
<pre>
window.innerHeight 瀏覽器內緣高度
window.innerWidth 瀏覽器內緣寬度
window.open() 開新視窗，()內放網址
window.close() 關掉視窗，只能關閉由JS自己打開的
window.moveTo() 移動視窗
window.resizeTo() 重設視窗大小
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
screen.availWidth 可用寬度
screen.availHeight
screen.colorDepth
screen.pixelDepth
</pre>
## window.location
<pre>
window.location.href 網址
window.location.hostname 域名
window.location.pathname 域名後的部分
window.location.protocol 傳輸協議
window.location.port 連接埠
window.location.assign() 令位置為()中內容
</pre>
## window.history
<pre>
history.back() 上一頁
history.forward() 下一頁
</pre>
## window.navigator
取得瀏覽器資訊
## JavaScript Popup Boxes
<pre>
window.alert() 提醒視窗
window.confirm() 詢問是否
window.prompt() 問題及輸入

用法:
var a;
a = window.prompt("answer")
</pre>