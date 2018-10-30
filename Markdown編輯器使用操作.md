# Markdown 編輯器常用指令介紹
***
快速連結  
[H1~H6使用方式](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C/_edit#%E6%A8%99%E7%B1%A4h1-h6)  

[粗體使用方法](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E4%BD%BF%E7%94%A8%E7%B2%97%E9%AB%94%E4%BD%BF%E7%94%A82%E5%80%8B%E5%89%8D%E5%BE%8C%E5%8C%85)  

[水平線使用方法](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E6%B0%B4%E5%B9%B3%E7%B7%9A)  

[斜體使用方法](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E4%BD%BF%E7%94%A8%E6%96%9C%E9%AB%94%E5%89%8D%E5%BE%8C%E7%94%A8%E5%BA%95%E7%B7%9A-_-%E5%89%8D%E5%BE%8C%E5%8C%85-_)  

[如何換行(三種)](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E5%A6%82%E4%BD%95%E6%8F%9B%E8%A1%8C)  

[如何加入程式碼 (支援種類)](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E5%A6%82%E4%BD%95%E5%8A%A0%E5%85%A5%E7%A8%8B%E5%BC%8F%E7%A2%BC%E9%AB%98%E4%BA%AE)  

[如何加入區塊(小區塊、大區塊、階層)](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E5%8A%A0%E5%85%A5%E5%8D%80%E5%A1%8A)  

[超連結使用方式](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E8%B6%85%E9%80%A3%E7%B5%90%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F)  

[圖片使用方式](https://github.com/jmfxxx/it-wiki/wiki/Markdown%E7%B7%A8%E8%BC%AF%E5%99%A8%E4%BD%BF%E7%94%A8%E6%93%8D%E4%BD%9C#%E5%9C%96%E7%89%87)  


---
* ## 標籤H1-H6(#) 
>**使用#來表示**
# 我是H1 
## 我是H2
### 我是H3 

```javascript
使用範例： 
h1 # 我是H1 
h2 ## 我是H2
h3 ### 我是H3 
h4 #### 我是H4
h5 ##### 我是H5
H6 ###### 我是H6
```
* ## 使用粗體(使用2個**前後包)
>* 文字使用粗體使用 **將文字前後包起來  
**我用粗體**

```javascript
範例：** 我用粗體 **
```
* ## 水平線
```script
使用範例： --- 或 ===
```
  
* ## 使用斜體(前後用底線 _ 前後包 _)
>* _我用斜體_  
(ex:_我用斜體_)  
   
```javascript
範例: _我用斜體_
```  
 
 ---  
*  ## 如何換行

1.換行操作方式 
> * 在每一行結尾處加入 “兩個空白” ,就會自動換行  
 
2.兩段文字中間空一行 : 
> * 兩段文字中間空一行再加上一個空格  

3.在文字中加入標籤 兩段文字中加入標籤
> * 使用"<br/>兩段文字中加入標籤 </br>"

* ## 如何加入程式碼(高亮)
>加入3個反引號，將程式包起來 ''' 或是4個空白
```html
使用範例: （3個反引號前後包)
'''javascript
var s = "JavaScript 語法高亮";
alert(s);
'''
```

執行結果 
```javascript
var s = "JavaScript 語法高亮";
alert(s);
```  
### markdown支援程式參考   
[Markdown程式語言支援參考網址](https://support.codebasehq.com/articles/tips-tricks/syntax-highlighting-in-markdown)  
https://support.codebasehq.com/articles/tips-tricks/syntax-highlighting-in-markdown  
  
* ## 加入區塊
>小區塊用1個反引號(`)  
```javascript
使用方式
'這是一個測試
```
---
執行結果:
`這是一個測試  
---
>大區塊用3個反引號(```)  
 
```javascript
使用方式:
```這是一個大區塊
```  

執行結果:  
```這是一個大區塊 ```  
---  

>多行區塊用大於符號(>)  
 
```javascript
使用方式:
>這是一個階層表示方式
```  

執行結果：
>這是一個表示階層方式  
---
>階層式區塊用兩個大於符號(>>)  
```javascript
>第一階層
>>第二階層
>>>第三階層
```  
執行結果：    
>第一階層
>>第二階層
>>>第三階層  

---  
* ## 超連結使用方式
>連外部超連結：
```javascript
使用方式:
[Yahoo 奇摩](http://tw.yahoo.com) 
或  
<http://tw.yahoo.com>
呈現方式不同
```
結果:  
[Yahoo 奇摩](http://tw.yahoo.com)  
 
<http://tw.yahoo.com>  
 
---  
>連內部超連結：

```javascript 
使用方法:
[GIT分支](/chapter_2_branch/git.html)
```  
 
結果  
[GIT分支](/chapter_3_branch/git.html)  

>文字帶超連結方式(另一種寫法)

```htmla
另一種超連結寫法：

I get 10 times more traffic from [Google] [1] than from
[Yahoo] [2] or [MSN] [3].

  [1]: http://google.com/        "Google搜尋"
  [2]: http://search.yahoo.com/  "Yahoo 搜尋"
  [3]: http://search.msn.com/    "MSN 搜尋"
```
結果  (數字1,2,3會有連結)
I get 10 times more traffic from [Google] [1] than from
[Yahoo] [2] or [MSN] [3].

  [1]: http://google.com/        "Google搜尋"
  [2]: http://search.yahoo.com/  "Yahoo 搜尋"
  [3]: http://search.msn.com/    "MSN 搜尋"  

* ## 圖片  

```javascript
使用方式:
![GITHUB](https://picsum.photos/300/200/?random=1 "git圖示")

[GITHUB]表示如果圖無出現時的文字
"git圖示" 表示 移到圖上時出現的說明
( ) 將檔案連結放於此處
https://picsum.photos/300/200/?random=1 是參考圖網站 可以變random後面數字
```  

結果
![GITHUB範例圖說明](https://picsum.photos/300/200/?random=1 "git圖示-範例")