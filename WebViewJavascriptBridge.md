Welcome to the superloop wiki!

### Native

<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
</head>
<body>
    <table>
        <tbody>
            <tr>
                <td><em>方法</em></td>
                <td><em>参数</em></td>
                <td><em>返回结果</em></td>
                <td><em>版本</em></td>
            </tr>
            <tr>
                <td>httpRequest</td>
                <td>{
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;type:'GET',
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;url:'http://api.superloop.com.cn/locations',
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;params:'{ id:20 }', // GET请求参数
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;data:'{ name:'test' }', // POST请求数据体
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;headers:'{ Access:'*/*' }' // 请求头信息
                    <br>}
                </td>
                <td>{
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;responseText:'{code:0,message:"success"}',
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;code:12004,
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;message:'当前网络不可用，请检测网络连接！',
                    <br> }
                </td>
                <td>1.0</td>
            </tr>
        </tbody>
    </table>
</body>
</html>

JS