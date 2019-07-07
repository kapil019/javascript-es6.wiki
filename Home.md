Welcome to the javascript-es6 wiki!

Call

```
var obj = {name:"Kapil"};

var greeting = function(a){
    return "welcome "+this.name + " " + a;
};

console.log(greeting.call(obj, "Chauhan"));

```
