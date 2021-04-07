# 第三週筆記
# 階層式樣式表( CSS | Cascading Style Sheets )
## 鎖定目標三種方式:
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
鎖定擁有屬性 id="p123" 的個體
```html
<style>
.p123{}
</style>
```
鎖定擁有屬性 class="p123" 的個體<br>
* 名有大小寫區別且不可以數字開頭
* Javascript只能收到id
* 單個id選擇器在一個文件只能被使用一次
* 可混搭，如:
```html
<style>
p.abc{}
</style>
```
鎖定```html <p class="abc"></p>```
```