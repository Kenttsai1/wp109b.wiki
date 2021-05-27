# CSS

## CSS Text
```
color屬性用於設置文本的顏色。顏色由以下指定：顏色名稱-如“紅色”
十六進制值-例如“＃ff0000”
RGB值-例如“ rgb（255,0,0）”
查看CSS顏色值以獲取可能的顏色值的完整列表。
```
```
Text Indentation 間距調整
使用text-indent
ex:
p {
  text-indent: 50px;
}
``` 
對齊
```
<p style="text-align:center;">Centered paragraph.</p>
三個調整 中左右 center,left,right
```
## CSS Fonts
```
在CSS中，有五個通用字體系列：

襯線字體在每個字母的邊緣都有一個較小的筆觸。它們營造出一種形式感和優雅感。

Sans-serif字體線條簡潔（不附加小筆劃）。它們營造出現代而簡約的外觀。

等寬字體-此處所有字母均具有相同的固定寬度。它們產生機械外觀。 

草書字體模仿了人類的筆跡。

幻想字體是裝飾性/俏皮字體。

使用font-family屬性指定文本的字體


```
## CSS Link
```
link可以跟其他style一起使用
像是color, font-family, background

狀態分別：
四個鏈接狀態為：
a:link -正常的，未訪問的鏈接

a:visited -用戶訪問過的鏈接

a:hover -用戶將鼠標懸停在鏈接上時的鏈接

a:active -點擊後的鏈接

```
## Table
```
HTML列表和CSS列表屬性

在HTML中，列表主要有兩種類型：

* 無序列表（<ul>）-列表項用項目符號標記
* 有序列表（<ol>）-列表項用數字或字母標記
* CSS列表屬性使您可以：


* 為有序列表設置不同的列表項標記
* 為無序列表設置不同的列表項標記
* 將圖像設置為列表項標記
* 向列表和列表項添加背景色

Table Size
寬度和高度由width和height屬性定義
要創建僅佔頁面一半的表，使用width: 50%
```

### Borders
```
要在CSS中指定表格邊框，要使用border屬性。

用<table>，<th>和<td>指定黑色邊框
```
## CSS Forms
```
1. 使用該width屬性確定輸入字段的寬度

2. input[type=text] -僅選擇文本字段

3.input[type=password] -僅選擇密碼字段

4.input[type=number] -僅選擇數字字段

5.使用該padding屬性可在文本字段內添加空間

6.使用該border屬性更改邊框的大小和顏色，並使用該border-radius屬性添加圓角
```


