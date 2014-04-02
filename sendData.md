数据发送
***

> 使用节流方法避免双击等重复提交

> 当返回数据中的status为5时自动弹出alert框


   * @param   {String}   发送地址
   * @param   {Object}   配置选项，如果为字符串则当做发送参数
   * @param   {Function} 请求返回后的回调方法

***
<table>
    <tr>
       <td>名字</td>
       <td>类型</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
        <td>dontCheck</td>
        <td>boolean </td>
        <td>false</td>
        <td>禁用节流方法</td>
    </tr>
    <tr>
        <td>showLoad</td>
        <td>boolean </td>
        <td>true</td>
        <td>显示load框</td>
    </tr>
    <tr>
        <td>sendTimeout</td>
        <td>Integer</td>
        <td></td>
        <td>设置发送延时</td>
    </tr>
    <tr>
        <td>type</td>
        <td>String</td>
        <td>POST</td>
        <td>发送类型</td>
    </tr>
    <tr>
        <td>async</td>
        <td>boolean </td>
        <td>true</td>
        <td>是否异步发送</td>
    </tr>
    <tr>
        <td>context</td>
        <td>object</td>
        <td></td>
        <td>回调函数中的this</td>
    </tr>
    <tr>
        <td>dataType</td>
        <td>string</td>
        <td>json</td>
        <td>数据类型</td>
    </tr>
    <tr>
        <td>alertPrompt</td>
        <td>boolean</td>
        <td>true</td>
        <td>当返回数据中的status为5时自动弹出alert框，并显示数据中的message或info</td>
    </tr>
</table>

***
```
wx.sendData("http://getData/getData",
   "a=1&b=2",
   function(data){
});
```