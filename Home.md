# HTML、CSS 基础
## 1. html的元素类型有哪些 （初级）
* 内联元素 `<a>、<span>、<i>、<em>、<strong>、<label>、<q>、<var>、<cite>、<code>`
* 块级元素 `<div>、<p>、<h1>...<h6>、<ol>、<ul>**、<dl>、<table>、<address>、<blockquote> 、<form> 、<section> 、<header> 、 <footer> `
## 2. 说一下盒模型（初级）
* css盒子模型包含了元素内容（content）、内边距（padding）、边框（border）、外边距（margin）几个要素。
* 盒子宽（高）度为 content + padding（两边的padding都要加） + border（两边的border都要加） + （margin：看怎么理解，说不加margin也说得通）
 
 例:`.box{
  width:20px;
  padding:5px;
  border:1px;
 }`
 其宽度为32px
* box-sizing 可以改变width的设置对象。 设置 box-sizing:border-box 的元素，上例的宽度为 20px




