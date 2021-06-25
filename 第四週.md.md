# CSS Advanced

## CSS Combinators
```
一個 CSS 選擇器可以包含多個簡單的選擇器。在簡單的選擇器之間，我們可以包含一個組合器。

CSS 中有四種不同的組合器：

後代選擇器（空格）

子選擇器 (>)

相鄰兄弟選擇器 (+)

一般同級選擇器 (~)
--------------------------------------------------------
Selector	   |  Example	| Example   description|
--------------------------------------------------------
element element	   |  div p	| Selects   all <p> elements inside <div> elements
element>element	   |  div > p	| Selects   all <p> elements where the parent is a <div> element
element+element	   |  div + p	| Selects the first <p> element that are placed immediately after <div> elements
element1~element2. |  p ~ ul	| Selects every <ul> element that are preceded by a <p> element
-------------------------------------------------------
```
## CSS Counters
```
CSS 計數器是由 CSS 維護的“變量”，其值可以通過 CSS 規則遞增(以跟踪它們被使用的次數)
計數器讓您可以根據內容在文檔中的位置調整內容的外觀

CSS 計數器就像“變量”。變量值可以通過 CSS 規則遞增（這將跟踪它們被使用的次數）。

要使用 CSS 計數器，我們將使用以下屬性：

counter-reset - 創建或重置計數器
counter-increment - 增加計數器值
content - 插入生成的內容
counter()或counters()函數 - 將計數器的值添加到元素

要使用 CSS 計數器，必須首先使用counter-reset

CSS 計數器屬性
---------------------------------
Property	   | Description|
---------------------------------
content	           | Used with the ::before and ::after pseudo-elements, to insert generated content
counter-increment. | Increments one or more counter values
counter-reset.     | Creates or resets one or more counters
---------------------------------
```
## *[CSS Website Layout](https://www.w3schools.com/css/css_website_layout.asp)
```
網站通常分為頁眉，菜單，內容和頁腳

```





