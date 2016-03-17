<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
</head>

<body>
    <h3>WebViewJavascriptBridge Wiki文档</h3>
    <h3>Native</h3>
    <table>
        <tbody>
            <tr>
                <td><em>方法</em></td>
                <td><em>描述</em></td>
                <td><em>参数</em></td>
                <td><em>回调</em></td>
                <td><em>版本</em></td>
            </tr>
            <tr>
                <td>navigate</td>
                <td>跳转到页面并打开url</td>
                <td>{
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;url:'file:///index.html', // url地址
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;target:'_blank',  // 跳转方式：_blank在新页面打开，空在当前页打开
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;pageName:'topics'
                    <br>}
                </td>
                <td>
                </td>
                <td>1.0</td>
            </tr>
            <tr>
                <td>httpRequest</td>
                <td>httpRequest请求</td>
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
            <tr>
                <td>alert</td>
                <td>普通弹出框</td>
                <td>{
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;content:'关注成功'
                    <br>}
                </td>
                <td>
                </td>
                <td>1.0</td>
            </tr>
        </tbody>
    </table>
    <br>
    <h3>JS</h3>
    <table>
        <tbody>
            <tr>
                <td><em>方法</em></td>
                <td><em>描述</em></td>
                <td><em>参数</em></td>
                <td><em>响应结果</em></td>
                <td><em>版本</em></td>
            </tr>
            <tr>
                <td>searchRenderResult</td>
                <td>渲染搜索结果页面</td>
                <td>{
                    <br>&nbsp;&nbsp;&nbsp;&nbsp;data:'{ name:'test' }'
                    <br>}
                </td>
                <td>
                </td>
                <td>1.0</td>
            </tr>
        </tbody>
    </table>
</body>

</html>
