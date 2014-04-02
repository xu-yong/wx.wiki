加载flash文件

***
   * @param   {String}    名字
   * @param   {Object}    属性
   * @param   {Object}    参数
   * @param   {Function}  加载后的回调方法
   * @return  {Object}    包含flash的object元素

```
wx.loadFlash("wx",
    {id:"wx-falsh",width:1,height:1},
    {wmode:"transparent"},
    function(flashObj){
    }
);
```