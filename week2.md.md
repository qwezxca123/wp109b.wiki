# 第二週筆記

## 常用
```html
<!DOCTYPE html>
<html>
<head>

<p style="color:red;">顏</p>

<p style="color:#fbabff;">色</p>

水平線
<hr>

跳<br>行

<p style="font-size:45px;">大</p>

<p style="font-size:150%;">小</p>

<p style="background-color:#abcdef;">背景色</p>

<p style="font-family:標楷體;">字體</p>

<p style="text-align:center;">置中</p>

<pre>
不  格
  式  化
</pre>

<b>粗</b>
<strong>體</strong>

<i>斜</i>
<em>體</em>

<mark>螢光筆</mark>

<del>刪除線</del>

<ins>底線</ins>

<sub>靠下</sub>

<sup>靠上</sup>

<bdo dir="rtl">西東的玩好</bdo><!--字反了過來(這不顯示)-->

<p style="border:2px solid #990099;">邊框</p>
<p style="border:2px dotted #999900;">點狀</p>
<p style="border:2px dashed #ffaa00;">虛線</p>

</html>
```

## css默認設置
```html
<style>
body {background-color:gray;}
h1 {font-size:66px;color:red;}
p {border:2px dashed #ffaa00;}
</style>
<h1>文字</h1>
<p>文字</p>
```

## css連結檔案
```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<h1>文字</h1>
<p>文字</p>
```

## 文字結構
Margin<br>
Border 邊框<br>
Padding<br>
Content 文字<br>

## Target
_self - 直接切換<br>
_blank - 新分頁<br>
_parent - 切換母視窗<br>
_top - 最外層開新分頁
```html
<a href="https://www.w3schools.com/" target="_blank">Visit W3Schools!</a>
```
## 圖片
```html
<img src="img_chania.jpg" alt="Flowers in Chania" width="460" height="345">
<img src="img_girl.jpg" alt="Girl in a jacket" style="width:500px;height:600px;">
```
*兩種不同的大小給定方式<br>
alt屬性:為找不到圖片連結時，顯示的說明

```html
<a href="default.asp">
<img src="smiley.gif" alt="HTML tutorial" style="width:42px;height:42px;">
</a>
```
圖片連結

## Tables 表格


