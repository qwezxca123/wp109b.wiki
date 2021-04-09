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