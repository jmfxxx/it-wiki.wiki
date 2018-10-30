# Markdown 編輯器常用指令介紹
***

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
  
* ##加入區塊
小區塊用1個反引號(`)
大區塊用3個反引號(```)
多行區塊用大於符號(>)
階層式區塊用兩個大於符號(>>)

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
![GITHUB](http://fakeimg.pl/440x320/282828/EAE0D0/ "git圖示")

[GITHUB]表示如果圖無出現時的文字
"git圖示" 表示 移到圖上時出現的說明
( ) 將檔案連結放於此處
```
結果
![GITHUB](https://dl.dropboxusercontent.com/u/2226591/GIT/dojocat.jpg "git圖示")