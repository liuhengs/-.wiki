 ## 1. 水平垂直居中
 * ### 水平居中
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>水平居中</title>
    <style>
        /**
        * 1、margin auto  位置大小
        * 2、postiion:absolute : 50%;margiin-left: -一半宽度 已知 transform : translate(-50%, -50%) 未知
        * 3、flex  justify-content center //未知
        * 4、行内：text-align center
        * 5、table  margin    位置大小
        * 6、fit-content 父级元素夹紧子元素   位置大小
        */  
        .clearfix{clear: both;}
        .center {width:100px;height:100px;background-color:black;margin-bottom: 10px;}
        .center1{margin:auto}
        .por{position: relative;height: 120px;}
        .center2{position: absolute;left: 50%; margin-left: -50px;margin-top: 10px; }
        .demo3{
            display: -webkit-flex;
            display: flex;
            justify-content: center;
        }
        .center3{width: auto;}
        .demo4{text-align: center;}
        .center4{
            display: inline-block;background-color: red;
        }
        .demo5{
            display: table;
            margin:auto;
            text-align: center;
        }
        .center5{
            display: inline-block;
        }

        .demo6{
            width: fit-content;
            margin: auto;
            
        }
        .center6{
            background-color: red;
        }

    </style>
</head>
<body>
    <div class="center center1"></div>
    <div class="por">
        <div class="center center2"></div>
    </div>
    
    <div class="demo3">
        <div class="center center3">ddd</div>
    </div>
   
    <div class="demo4">
        <div class="center center4"></div>
    </div>
    
    <div class="demo5">
        <div class="center center5"></div>
    </div>
    
    <div class="demo6">
        <div class="center  center6">大发大发</div>
    </div>

    <div class="demo7">
        <div class="center center7"></div>
    </div>
   
</body>
</html>
```
* ### 垂直居中  
```
           .mid {    
                width: 100px;    
                height: 100px;    
                background-color: #000;    
            }    
            .mid1 {    
                position: absolute;    
                left: 0;  
                right: 0;  
                top: 0;  
                bottom: 0;  
                margin: auto 0;  
            } /* 元素绝对定位，上下左右均设0，margin auto */
            .mid2 {
                line-height: 100px; /*单行，多用于单行文字*/
            }
           .mid3 {  
                position: absolute;  
                top: 50%;  
                margin-top: -50px;/*元素的负一半px*/  
            }
            .mid4 {  
                position: absolute;  
                top: 50%;  
                transform: translateY(-50%); 
                /*或者：margin-top:元素的负一半px*/  
            }
            .mid5 {  
                display: flex;  
                align-items: center;  
            }
            .demo2 {  
                display: table;  
                height: 100px;  
            }  
            .mid6 {  
                display: table-cell;  
            }  
```
## 2.三栏布局
* 双飞燕布局
```
 <style>
      .content {
        float: left;
        width: 100%;
      }
      .left,
      .right {
        float: left;
      }
      .center {
        height: 500px;
        background-color: green;
        margin: 0 150px 0 200px;
      }
      .left {
        width: 200px;
        height: 500px;
        margin-left: -100%;
        background-color: red;
      }
      .right {
        width: 150px;
        height: 500px;
        margin-left: -150px;
        background-color: yellow;
      }
    </style>
    <div class="content">
      <div class="center">test test test test test test test test test test test test test test</div>
    </div>
    <div class="left"></div>
    <div class="right"></div>
```
* 圣杯布局
```
<style>
            body {
                min-width: 550px;
            }
            .content {
                padding-left: 200px;
                padding-right: 150px;
            }
            .center {
                width: 100%;
                height: 500px;
                word-wrap: break-word;
                word-break: break-all;
                background-color: green;
                float: left;
            }
            .left {
                width: 200px;
                height: 500px;
                background-color: red;
                float: left;
                position: relative;
                right: 200px;
                margin-left: -100%;
            }
            .right {
                width: 150px;
                height: 500px;
                float: left;
                background-color: yellow;
                margin-left: -150px;
                position: relative;
                right: -150px;
            }
        </style>
        <div class="content">
            <div class="center">p</div>
            <div class="left">asdfghyuio</div>
            <div class="right">./././././</div>
        </div>
```
