本地存储，在低版本下使用flash解决，而flash是动态加载的，所以需要用回调函数来处理

***
   * @param   {String}    名字
   * @param   {String}    参数
   * @param   {Function}  通过回调方法获取值

```
wx.data("aa",1,function(isSucc){
  if(isSucc)
   alert("添加成功");
});
wx.data("aa",function(value){});//获取aa值
wx.data("aa",-1);//删除aa值
```