var id = 'GLOBAL'; 

var obj = {

 id: 'OBJ', 

 a: function(){ console.log(this.id); },

 b: () => { console.log(this.id); }

 };

var obj2 = {

   Id: 'obj2',

   obj: obj

}

obj2.obj.a();

var d = obj2.obj.a

obj.b();

d();

//2
function foo(){   
  console.log(a); 
} 

function bar(){     
   var a = 3;    
   foo(); 
} 

var a = 2;
 bar();