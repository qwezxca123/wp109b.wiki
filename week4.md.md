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