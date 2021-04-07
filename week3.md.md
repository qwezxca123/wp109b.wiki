# 第三週筆記
# 階層式樣式表( CSS | Cascading Style Sheets )
## 目標選擇器:
```html
<style>
p{}
</style>
```
鎖定所有```<p></p>```
```html
<style>
#p123{}
</style>
```
鎖定擁有屬性 id="p123" 的元素
```html
<style>
.p123{}
</style>
```
鎖定擁有屬性 class="p123" 的元素
* 名有大小寫區別且不可以數字開頭
* Javascript只能收到id
* 單個id選擇器在一個文件只能被使用一次
* 可混搭，如:
```html
<style>
p.abc{}
</style>
```
鎖定```<p class="abc"></p>```
* 通用選擇器
```html
<style>
*{}
</style>
```
將套用到所有元素上
* 同時使用多個選擇器
```html
<style>
h1,p,.c,#a {}
</style>