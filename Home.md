```
var data = [
 {"cat":"IT","company":"Apple", "price":"200"},
 {"cat":"IT","company":"Apple", "price":"100"},
 {"cat":"IT","company":"Google", "price": "100"},
 {"cat":"IT","company":"Apple", "price": "100"},
 {"cat":"TT","company":"Google", "price": "500"}
];

var result = data.reduce(function(r, o) {
    if (r[o.company]){
       r[o.company].price += Number(o.price);
    } else
        if(o.company==='Apple'){
         r[o.company] = {price: Number(o.price)}
    }
    return r;
}, {});
result // { Apple: { price: 400 } }
```