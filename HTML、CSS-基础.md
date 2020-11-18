# HTML、CSS 基础
## 1. html的元素类型有哪些 （初级）
* 内联元素 `<a>、<span>、<i>、<em>、<strong>、<label>、<q>、<var>、<cite>、<code>`
* 块级元素 `<div>、<p>、<h1>...<h6>、<ol>、<ul>**、<dl>、<table>、<address>、<blockquote> 、<form> 、<section> 、<header> 、 <footer> `
## 2. 说一下盒模型（初级）
* css盒子模型包含了元素内容（content）、内边距（padding）、边框（border）、外边距（margin）几个要素。
* 盒子宽（高）度为 content + padding（两边的padding都要加） + border（两边的border都要加） + （margin：看怎么理解，说不加margin也说得通）
 
   例1:`.box{
     width:20px;  
     padding:5px;  
     border:1px;  
   }`  
   其宽度为32px
* box-sizing 可以改变width的设置对象。 设置 box-sizing:border-box 的元素，例1的宽度为 20px

## 3.flex布局了解多少（初级+）
* ### 要点1：弹性布局、自适应 
如果不继续答，启发问，说一下他的一些属性
* ###  要点2 容器属性
> * flex-direction  （决定主轴的方向）
> * 值：row | row-reverse | column | column-reverse
> * flex-wrap   (如何换行) 
> * 值： nowrap | wrap | wrap-reverse;
> * flex-flow (flex-direction属性和flex-wrap属性的简写形式，默认值为row nowrap) (不扣分)
> * justify-content （定义了项目在主轴上的对齐方式）
> * 值：flex-start | flex-end | center | space-between | space-around;
> * align-items （交叉轴上如何对齐）
> * 值：flex-start | flex-end | center | baseline | stretch
> * align-content 定义了多根轴线的对齐方式。如果项目只有一根轴线，该属性不起作用 （交叉轴的对齐方式）
> * 值：flex-start | flex-end | center | space-between | space-around | stretch;
* ### 要点3:项目属性（容器内元素） 
> * order 属性定义项目的排列顺序。数值越小，排列越靠前，默认为0。
> * flex-grow 属性定义项目的放大比例，默认为0，即如果存在剩余空间，也不放大。
> * flex-shrink属性定义了项目的缩小比例，默认为1，即如果空间不足，该项目将缩小。为0时不缩小
> * flex-basis 属性定义了在分配多余空间之前，项目占据的主轴空间（main size）。浏览器根据这个属性，计算主轴是否有多余空间。它的默认值为auto，即项目的本来大小。
> * flex  flex-grow, flex-shrink 和 flex-basis的简写，默认值为0 1 auto。后两个属性可选。
> * align-self 属性允许单个项目有与其他项目不一样的对齐方式，可覆盖align-items属性。默认值为auto，表示继承父元素的align-items属性，如果没有父元素，则等同于stretch。

## 4、清除浮动的方式有哪些
* ###  要点1: 浮动元素下面追加clear:both的元素（初级）
  一般做法：  
 `.clearfix:after {
    content: '';
    display: table;
    clear: both;
}`
* ### 要点2：通过形成BFC（Block fomatting context）来清除浮动（初级+）
> * 根元素或其它包含它的元素  
> * **浮动元素 (元素的 float 不是 none)** 
> * **绝对定位元素 (元素具有 position 为 absolute 或 fixed)** 
> * **内联块 (元素具有 display: inline-block)**
> * 表格单元格 (元素具有 display: table-cell，HTML表格单元格默认属性)
> * 表格标题 (元素具有 display: table-caption, HTML表格标题默认属性)
> * **具有overflow 且值不是 visible 的块元素，**
> * display: flow-root
> * column-span: all 应当总是会创建一个新的格式化上下文，即便具有 column-span: all 的元素并不被包裹在一个多列容器中。
## 5.position的值和其意义
* ### static 默认值
* ### absolute 绝对定位
> * **absolute 元素脱离了文档结构。** 会产生破坏性，导致父元素坍塌。（此时你应该能立刻想起来，float 元素也会脱离文档结构。）
> * absolute 元素有包裹性
> * absolute 元素具有“跟随性”。虽然 absolute 元素脱离了文档结构，但是它的位置并没有发生变化，还是老老实实地呆在它原本的位置，因为我们此时没有设置 top、left 的值。
> * absolute 元素会悬浮在页面上方，会遮挡住下方的页面内容。
* ### relative 相对定位
> * relative 会导致自身位置的相对变化，而不会影响其他元素的位置、大小。
> * 会产生新的上下文
* ### fixed 固定定位
> * 其实 fixed 和 absolute 是一样的，唯一的区别在于：absolute 元素是根据最近的定位上下文确定位置，而 fixed 根据 window （或者 iframe）确定位置。
* ### inherit 继承父级的position





