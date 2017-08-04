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

## 禁止冒泡事件

``` javascript
 var div = document.getElementById('floatLayer');
            div.addEventListener('touchstart', function (e) {
                //touchstart:触摸开始的一瞬间，这里的e包含的触摸一瞬间所触摸的元素的信息
                e.preventDefault();
            });
            div.addEventListener('touchmove', function (e) {
                //touchmove:触摸进行时，这里的e包含的触摸的元素信息
            });
            div.addEventListener('touchend', function (e) {
                //touchend:触摸结束的一瞬间，这里的e没有多大的作用
            });
```

