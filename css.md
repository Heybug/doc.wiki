# css设置文字不换行

``` css
overflow:hidden;
 text-overflow:ellipsis;
 white-space:nowrap;
 width:210px;
// 多行不换行
display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 3;
overflow: hidden;
```

# display:flex 兼容
``` css
 display: -webkit-box;
 display: -webkit-flex;
 display: flex;
 display: -ms-inline-flexbox;
```

## align-items
``` css
-webkit-box-align: center;
-webkit-align-items: center;
align-items: center;
```

# 设置全局的CSS样式，避免图中的长按弹出菜单与选中文本的行为
```css
a, img {
  /* 禁止长按链接与图片弹出菜单 */
   -webkit-touch-callout: none;
 }

 html, body {
   /* 禁止选中文本（如无文本选中需求，此为必选项） */
   -webkit-user-select: none;
    user-select: none;
}
```

[清除浮动](https://zhuanlan.zhihu.com/p/25864796)



## 博客

https://doubleray.win/2017/02/03/js-effect/#section-8