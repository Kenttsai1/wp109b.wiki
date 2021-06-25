# DOM

## DOM Methods
```
HTML DOM方法操作，可以(在HTML元素）執行。

HTML DOM 屬性是您可以設置或更改的（HTML 元素的）值。

可以使用 JavaScript（以及其他編程語言）訪問 HTML DOM。

在 DOM 中，所有 HTML 元素都被定義為對象。

編程接口是每個對象的屬性和方法。

一個屬性是一個值，你可以獲取或設置（如更改HTML元素的內容）。

一個方法是你可以做的（如添加或刪除HTML元素）的動作。


```
 ## DOM Document
```
HTML DOM 文檔對象
文檔對象代表您的網頁。

如果您想訪問 HTML 頁面中的任何元素，您總是從訪問文檔對像開始。

下面是一些關於如何使用文檔對象訪問和操作 HTML 的示例。

element.innerHTML =  new html content	| Change the inner HTML of an element
element.attribute = new value	        | Change the attribute value of an HTML element
element.style.property = new style	| Change the style of an HTML element
Method	                                | Description
element.setAttribute(attribute, value)	| Change the attribute value of an HTML element
```
## DOM Elements
```
查找 HTML 元素
通常，您希望使用 JavaScript 來操作 HTML 元素。

為此，您必須先找到元素。做這件事有很多種方法：

通過 id 查找 HTML 元素
按標籤名稱查找 HTML 元素
按類名查找 HTML 元素
通過 CSS 選擇器查找 HTML 元素
通過 HTML 對象集合查找 HTML 元素
按 ID 查找 HTML 元素
在 DOM 中查找 HTML 元素的最簡單方法是使用元素 id。

此示例查找具有以下元素的元素id="intro"

通過 CSS 選擇器查找 HTML 元素
如果要查找與指定 CSS 選擇器（id、類名、類型、屬性、屬性值等）匹配的所有 HTML 元素，請使用該querySelectorAll()方法。
此示例返回所有<p>帶有 的元素的列表class="intro"。

通過 HTML 對象集合查找 HTML 元素
此示例id="frm1"在 forms 集合中查找帶有,的表單元素，並顯示所有元素值：
```
## Changing HTML
```
更改 HTML 內容
修改 HTML 元素內容的最簡單方法是使用innerHTML屬性。

要更改 HTML 元素的內容，請使用以下語法：

document.getElementById(id).innerHTML = new HTML
```
## Changing CSS
```
更改 HTML 樣式
要更改 HTML 元素的樣式，請使用以下語法：

document.getElementById(id).style.property = new style
```





