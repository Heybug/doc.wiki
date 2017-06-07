# javascript
http://www.jb51.net/article/74442.htm

``` javascript
function cc(dd,dadd){
    //可以加上错误处理
    var a = new Date(dd);
    a = a.valueOf();
    a = a - dadd * 24 * 60 * 60 * 1000;
    a = new Date(a);
    console.log(a.getFullYear() + "年" + (a.getMonth() + 1) + "月" + a.getDate() + "日");
}
cc("04/01/2017",1);
```

