表单验证

***
<table>
    <tr>
       <td>Form属性</td>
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
    <tr>
       <td></td>
       <td></td>
       <td></td>
       <td></td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td></td>
       <td></td>
    </tr>
</table>