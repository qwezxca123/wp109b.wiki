# 第十三週
## Related Pages for Web Storage API
<pre>
window.localStorage.變數	紀錄值，無限期
window.sessionStorage.變數	紀錄值，直到離開伺服器
</pre>
## Canvas 畫板
<pre>
var c=canvas.getContext("2d");	取得canvas的2d內容節點
c.drawImage(p,x,y);		在c的位置(x,y)畫上p
c.beginPath();			開始畫
c.strokeStyle="red";		設定畫筆顏色
c.rect(x,y,a,b);		從(x,y)畫長寬為(b,a)的方框
c.fillStyle="#0000FF";		設定填充顏色
c.fillRect(x,y,a,b);		從(x,y)畫長寬為(b,a)的方形
c.strokeStyle = "black";	
c.lineWidth = 5;		設定筆寬
c.arc(x,y,r,0,p);		從(x,y)畫半徑為r的弧，p為以圓周率表角度，兩個pi為一個圓
c.stroke();			完成
c.clearRect(x,y,a,b);		從(x,y)起清除長寬為(b,a)的畫板
window.requestAnimationFrame(a);	通知瀏覽器要製作動畫，a為改變的函式(需呼叫window.requestAnimationFrame(a);)
c.font = '18pt Calibri';	設定字體
c.fillStyle = 'black';		
c.fillText(message,x,y);	從(x,y)寫出message
c.moveTo(x,y)			將路徑起點移到(x,y)
c.lineTo(x,y)			從最後的點連接到(x,y)
</pre>