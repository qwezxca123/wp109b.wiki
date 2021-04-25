# 第五週 (JavaScript)
## document.getElementById
document.getElementById('ID') | 定位 Id 為 ID 的元素<br><br>
document.getElementById('ID').屬性 | 定位 Id 為 ID 的元素的屬性<br><br>
document.getElementById('ID').屬性="A" | 令 Id 為 ID 的元素的屬性的值為A<br><br>
document.getElementById('ID').style.屬性 = "A" |令 Id 為 ID 的元素的CSS屬性的值為A<br>
補充:Javascript中用以修改CSS的屬性長的跟原CSS中屬性不同，例:CSS中font-size大小寫隨意，Javascript中則為fontSize，大小寫不可變。<br><br>
例:
```html
<!DOCTYPE html>
<html>

<body>

<p style="font-size:50px" id="a"> ABC </p>

<button onclick="document.getElementById('a').style.fontSize='100px'">button</button>

<button onclick="document.getElementById('a').style.fontSize='50px'">button</button>

<button onclick="document.getElementById('a').innerHTML='pic_bulbon.gif'">button</button>

<button onclick="document.getElementById('a').innerHTML='???'">button</button>

</body>
</html>
```
## 定義函式
```html
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>
</head>
<body>

<p id="demo">A Paragraph.</p>

<button type="button" onclick="myFunction()">Try it</button>

</body>
</html> 
```
```Javascriptr
function star(a) {
    for(var i=0;i<a;i++) console.log("*")
}
star(5)
```