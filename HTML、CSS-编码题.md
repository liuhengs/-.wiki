 ## 1. 水平垂直居中
* 水平居中
* 垂直居中  
          `<style>
           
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
        </style>`  
`       <div class="demo1">  
            <div class="mid mid1"></div>  
        </div>  
         <!-- mid1-mid5 用上边这个结构 -->
   
        <div class="demo2">  
            <div class="mid6">ddd</div>  
        </div>  
`
  