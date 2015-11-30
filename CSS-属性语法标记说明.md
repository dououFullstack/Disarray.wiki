### CSS 属性语法标记说明： 

##### 1 字体样式(Font Style)  序号 中文说明 标记语法   
  -  字体样式 {font:font-style font-variant font-weight font-size font-family}   
  -  字体类型 {font-family:"字体1","字体2","字体3",...}    
  -  字体大小 {font-size:数值|inherit| medium| large| larger| x-large| xx-large| small| smaller| x-small| xx-small}    
  -  字体风格 {font-style:inherit|italic|normal|oblique}  
  -  字体粗细 {font-weight:100-900|bold|bolder|lighter|normal;}   
  -  字体颜色 {color:数值;}   
  -  阴影颜色 {text-shadow:16位色值}   
  -  字体行高 {line-height:数值|inherit|normal;}  
  -  字 间 距 {letter-spacing:数值|inherit|normal}  
  -  单词间距{word-spacing:数值|inherit|normal}  
  -  字体变形{font-variant:inherit|normal|small-cps }    
  -  英文转换{text-transform:inherit|none|capitalize|uppercase|lowercase}  
  -  字体变形{font-size-adjust:inherit|none}   
  -  字体    {font-stretch:condensed|expanded|extra-condensed|extra-expanded|inherit|narrower|normal| semi-condensed|semi-expanded|ultra-condensed|ultra-expanded|wider}     

##### 2 文本样式(Text Style)   序号 中文说明 标记语法   
 -  行 间 距 {line-height:数值|inherit|normal;}    
 -  文本修饰 {text-decoration:inherit|none|underline|overline|line-through|blink}  
 -  段首空格   {text-indent:数值|inherit}   
 - 水平对齐 {text-align:left|right|center|justify}    
 - 垂直对齐 {vertical-align:inherit|top|bottom|text-top|text-bottom|baseline|middle|sub|super}   
 - 书写方式 {writing-mode:lr-tb|tb-rl}    
 
##### 3 背景样式   序号 中文说明 标记语法   
 - 1 背景颜色 {background-color:数值}   
 - 2 背景图片 {background-image: url(URL)|none}   
 - 3 背景重复 {background-repeat:inherit|no-repeat|repeat|repeat-x|repeat-y}  
 - 4 背景固定 {background-attachment:fixed|scroll}   
 - 5 背景定位 {background-position:数值|top|bottom|left|right|center}   
 - 6 背影样式 {background:背景颜色|背景图象|背景重复|背景附件|背景位置} 

##### 4 框架样式(Box Style)   序号 中文说明 标记语法   
 - 1 边界留白 {margin:margin-top margin-right margin-bottom margin-left}   
 - 2 补  白 {padding:padding-top padding-right padding-bottom padding-left}   
 - 3 边框宽度 {border-width:border-top-width border-right-width border-bottom-width border-left-width}    宽度值： thin|medium|thick|数值   
 - 4 边框颜色 {border-color:数值 数值 数值 数值}  数值：分别代表top、right、bottom、left颜色值   
 - 5 边框风格 {border-style:none|hidden|inherit|dashed|solid|double|inset|outset|ridge|groove}  
 - 6 边  框 {border:border-width border-style color}  
   * 上 边 框 {border-top:border-top-width border-style color}    
   * 右 边 框 {border-right:border-right-width border-style color}    
   * 下 边 框 {border-bottom:border-bottom-width border-style color}    
   * 左 边 框 {border-left:border-left-width border-style color}  
 - 7 宽  度 {width:长度|百分比| auto}  
 - 8 高  度 {height:数值|auto}  
 - 9 漂  浮 {float:left|right|none}   
 - 10 清  除 {clear:none|left|right|both}    

##### 5 分类列表   序号 中文说明 标记语法   
  - 1 控制显示 {display:none|block|inline|list-item}  
  - 2 控制空白 {white-space:normal|pre|nowarp}  
  - 3 符号列表 {list-style-type:disc|circle|square|decimal|lower-roman|upper-roman|lower-alpha|upper-alpha|none}   
  - 4 图形列表 {list-style-image:URL}   
  - 5 位置列表 {list-style-position:inside|outside}   
  - 6 目录列表 {list-style:目录样式类型|目录样式位置|url}  
  - 7 鼠标形状 {cursor:hand|crosshair|text|wait|move|help|e-resize|nw-resize|w-resize|s-resize|se-resize|sw-resize}    

#### word-wrap 
1. word-wrap是控制换行的。使用break-word时，是将强制换行。中文没有任何问题，英文语句也没问题。但是对于长串的英文，就不起作用。
2. break-word是控制是否断词的。normal是默认情况，英文单词不被拆开。
3. break-all，是断开单词。在单词到边界时，下个字母自动到下一行。主要解决了长串英文的问题。
4. keep-all，是指Chinese, Japanese, and Korean不断词。即只用此时，不用word-wrap，中文就不会换行了。（英文语句正常。）
  - ie下：使用word-wrap:break-word;所有的都正常。
  - ff下：如这2个都不用的话，中文不会出任何问题。英文语句也不会出问题。但是，长串英文会出问题。为了解决长串英文，一般用word-wrap:break-word;word-break:break-all;。但是，此方式会导致，普通的英文语句中的单词会被断开（ie下也是）。目前主要的问题存在于 长串英文 和 英文单词被断开。其实长串英文就是一个比较长的单词而已。即英文单词应不应该被断开那？那问题很明显了，显然不应该被断开了。对于长串英文，就是恶意的东西，自然不用去管了。但是，也要想些办法，不让它把容器撑大用overflow:auto; ie下，长串会自动折行。ff下，长串会被遮盖。所以，综上，最好的方式是word-wrap:break-word; overflow:hidden;而不是word-wrap:break-word;word-break:break-all;。