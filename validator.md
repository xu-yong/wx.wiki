表单验证

***
### Form属性
<table>
    <tr>
       <td></td>
       <td>描述</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>wx-validator</td>
       <td>表单验证的开始</td>
       <td></td>
       <td>必选</td>
    </tr>
    <tr>
       <td>wx-validator-error-tag</td>
       <td>显示错误的标签</td>
       <td>span</td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-error-class</td>
       <td>显示错误的class  多个以空格分隔</td>
       <td>error-text</td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-ajax</td>
       <td>表示表单以ajax方式提交</td>
       <td>false</td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-ajax- action</td>
       <td width="400px">表单提交后的预设动作，根据返回数据自动弹框，如返回的数据是：{status:1,info:”提交成功”}，则弹出alert并显示”提交成功”字样，点击确定有两种预设动作。<br>
reload：更新 <br>
jump:跳转（根据返回data中的jump值跳转）<br>
back：返回上一页
</td>
       <td></td>
       <td>可选</td>
    </tr>
</table>

### Submit按钮
<table>
    <tr>
       <td></td>
       <td>描述</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>wx-validator-submit-error</td>
       <td>当检测到有此id的元素或有此行内属性，并且表单验证未通过时将被显示</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-submit-confirm</td>
       <td>在所有验证通过后弹出此属性的confirm框，点确定后继续提交表单</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-get-error</td>
       <td>当点击提交按钮时，显示未通过元素的错误信息</td>
       <td></td>
       <td>可选</td>
    </tr>
</table>

### Input、Textare、select通用属性
<table>
    <tr>
       <td></td>
       <td>描述</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>wx-validator-notip</td>
       <td>需要验证又不想有提示</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-show-type</td>
       <td>显示方式，值为pop时弹出显示注意：仅支持行内错误提示方式</td>
       <td>normal</td>
       <td>可选</td>
    </tr>
    <tr>
       <td colspan="4" >注意：仅支持行内错误提示方式</td>
    </tr>
</table>

### Input、Textare验证属性
<table>
    <tr>
       <td></td>
       <td>描述</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>wx-validator-rule</td>
       <td>验证规则，如不填写此元素不在验证范围，多属性以“|”隔开</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-param</td>
       <td>验证规则参数，多属性以“|”隔开，注意：要和规则保持顺序一致</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-placeholder</td>
       <td>框内提示（目的是支持ie6）</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-event-type</td>
       <td>事件类型</td>
       <td>blur</td>
       <td>可选</td>
    </tr>
    <tr>
       <td>wx-validator-left-show</td>
       <td>显示剩余字数</td>
       <td></td>
       <td>此选项值为总数</td>
    </tr>
    <tr>
       <td>wx-validator-left-mode</td>
       <td>剩余字数计算方式</td>
       <td>normal</td>
       <td>分为normal和byte两种，byte为一个汉字占两个字符</td>
    </tr>
    <tr>
       <td colspan="4">
1、在页面任何位置加入id为wx-validator-输入框name属性-规则 的元素，例如：&lt;span id=” wx-validator-email- required”&gt;请填写电子邮箱地址&lt;/span&gt;<br>
2、在元素中写错误信息，属性名为：wx-validator-输入框name属性-规则 例如：wx-validator-email- required=”请填写电子邮箱地址”<br>
3、若不添加任何错误信息则显示默认提示（详见附表一）<br>
4、如果需要验证又不想有提示请添加wx-validator-notip<br>
5、wx-validator-输入框name属性-success 当输入框的所有验证规则都通过后，显示以此名称为id的元素<br>
6、wx-validator-输入框name属性-error 很多时候一个input可能会有很多验证规则，但又不需要每种验证的错误都显示就可以用此属性。
</td>

    </tr>
</table>

### select验证属性
<table>
    <tr>
       <td></td>
       <td>描述</td>
       <td>默认</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>wx-validator-error-value</td>
       <td>Option的错误值，会在失去焦点的时候验证</td>
       <td></td>
       <td>可选</td>
    </tr>
    <tr>
       <td colspan="4">错误提示
1、 在页面任何位置加入id为wx-validator-选项name属性-error 的元素，例如：&lt;span id=” wx-validator-city- error”&gt;请选择城市 &lt;/span&gt;<br>
2、在元素中写错误信息，属性名为：wx-validator选项name属性- error 例如：wx-validator- city - error =” 请选择城市”
</td>
    </tr>
</table>

### checkbox验证属性
1、在页面任何位置加入id为wx-validator-复选框name-nocheck 的元素，例如：&lt;span id=” wx-validator-remember- nocheck”&gt;请记住我&lt;/span&gt;<br>
2、在元素中写错误信息，属性名为：wx-validator-复选框name-nocheck 例如：wx-validator- remember - nocheck =” 请记住我”

### 注意事项
1、通过wx.validator.config. validatorPrefix设置当前页面所有表单的验证前缀<br>
2、当使用ajax提交数据时，可window下定义和form name一样名字的函数，例如：<br>
`<form wx-validator wx-validator-ajax name="abc"  action="url"></form>`<br>
`<script>`<br>
`  function abc_before($form,$target){}  //当所有验证通过后在ajax发送前调用此方法，要求有bool类型的返回值，如果为false则阻挡请求发送`<br>
`  function abc(data){}  //data为返回的数据`<br>
`</script>`<br>
3、通过调用wx.validator.addNewRule为表单添加新验证方法，例如：<br>
`// ruleName验证规则名称 // errorMessage 默认错误提示信息  //fn 验证方法，传入value和param`<br>
`wx.validator.addNewRule = function(ruleName,errorMessage,fn){} `<br>
4、设置当前页面所有规则的默认提示，例如：<br>
`wx.validator.config.required = “必填”`

### 附表一
<table>
    <tr>
       <td>规则</td>
       <td>默认提示语</td>
       <td>备注</td>
    </tr>
    <tr>
       <td>required</td>
       <td>不能为空</td>
       <td>必填</td>
    </tr>
    <tr>
       <td>email</td>
       <td>请填写正确的电子邮箱</td>
       <td>电子邮件</td>
    </tr>
    <tr>
       <td>mobile</td>
       <td>请填写正确的手机号码</td>
       <td>手机号码</td>
    </tr>
    <tr>
       <td>telphone</td>
       <td>请填写正确的固定电话</td>
       <td>固定电话</td>
    </tr>
    <tr>
       <td>range</td>
       <td>请输入区间在@的数字或字母</td>
       <td>数字范围</td>
    </tr>
    <tr>
       <td>min</td>
       <td>请输入不小于@的数字或字母</td>
       <td>最小数字</td>
    </tr>
    <tr>
       <td>max</td>
       <td>请输入不大于@的数字或字母</td>
       <td>最大数字</td>
    </tr>
    <tr>
       <td>rangeEqual</td>
       <td>请输入@位的数字或字母</td>
       <td>位数相等</td>
    </tr>
    <tr>
       <td>rangelength</td>
       <td>请输入@位的数字或字母</td>
       <td>位数区间，写法2-8</td>
    </tr>
    <tr>
       <td>minLength</td>
       <td>请输入不小于@位的数字或字母</td>
       <td>最小长度</td>
    </tr>
    <tr>
       <td>maxLength</td>
       <td>请输入不大于@位的数字或字母</td>
       <td>最大长度</td>
    </tr>
    <tr>
       <td>byteRangeEqual</td>
       <td>请输入@位的数字或字母</td>
       <td>一个汉字按2个长度处理</td>
    </tr>
    <tr>
       <td>byteRangeLength</td>
       <td>请输入@位的数字或字母</td>
       <td>一个汉字按2个长度处理</td>
    </tr>
    <tr>
       <td>byteMinLength</td>
       <td>请输入不小于@位的数字或字母</td>
       <td>一个汉字按2个长度处理</td>
    </tr>
    <tr>
       <td>byteMaxLength</td>
       <td>请输入不大于@位的数字或字母</td>
       <td>一个汉字按2个长度处理</td>
    </tr>    
    <tr>
       <td>equalTo</td>
       <td>请保持所填写的内容一致</td>
       <td>与某元素值相等，参数为比较元素的name值</td>
    </tr>
    <tr>
       <td>digits</td>
       <td>填写数字</td>
       <td>纯自然数</td>
    </tr>
    <tr>
       <td>post</td>
       <td>请填写正确的邮编号码</td>
       <td>邮编</td>
    </tr>
    <tr>
       <td>noSymbol</td>
       <td>不能有符号</td>
       <td>无符号</td>
    </tr>
    <tr>
       <td>url</td>
       <td>使用正确格式，如http://www.website.com</td>
       <td>url地址</td>
    </tr>
</table>