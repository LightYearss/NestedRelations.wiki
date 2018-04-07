# HTML5的元素嵌套规则
## 1.引言
在写html时，我们常常将元素分成：
1. 块级元素
div、h1~h6、address、blockquote、center、dir、dl、dt、dd、fieldset、form、hr、isindex、menu、noframes、noscript、ol、p、pre、table、ul ...
* 特点：总是在新行上开始，高度、行高以及顶和底边距都可控制，宽度缺省是它的容器的100%，除非设定一个宽度。
* 功能：主要用来搭建网站架构、页面布局、承载内容。
2. 行内元素
span、a、abbr、acronym、b、bdo、big、br、cite、code、dfn、em、font、i、img、input、kbd、label、q、s、samp、select、small、strike、strong、sub、sup、textarea、tt、u、var ...
* 特点：和其他元素都在一行上，高、行高及顶和底边距不可改变，宽度就是它的文字或图片的宽度，不可改变。
* 功能：用于加强内容显示,控制细节，例如：加粗、斜体等等。

## 2.W3C在最新的HTML5规范中对元素的分类方式：
![](https://www.w3.org/TR/html5/images/content-venn.png)

如上图所示，W3C没有用块级元素和行内元素对元素进行分类，而是按照**Flow**（流式元素）、**Heading**（标题元素）、**Sectioning**（章节元素）、**Phrasing**（段落元素）、**Embedded**（嵌入元素）、**Interactive**（交互元素）、**Metadata**（元数据元素）来进行分类。



