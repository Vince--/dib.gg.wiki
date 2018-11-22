<table>
<thead>
<tr>
<th>方法</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET</td>
<td>从服务器取出资源（一项或多项）。</td>
<tr>
<td>POST</td>
<td>在服务器新建一个资源。</td>
<tr>
<td>PUT</td>
<td>在服务器更新资源（客户端提供改变后的完整资源）。</td>
<tr>
<td>PATCH</td>
<td>在服务器更新资源（客户端提供改变的属性）。</td>
<tr>
<td>DELETE</td>
<td>从服务器删除资源。</td>
<tr>
</tbody>
</table>
<br>
【错误处理】
如果状态码是4xx，就应该向用户返回出错信息。一般来说，返回的信息中将error作为键名，出错信息作为键值即可。<br>
<code>
{
    error: "Invalid API key"
}
</code>
<br><br>
###  接口地址：api.dib.gg/v1/
<table>
<thead>
<tr>
<th>接口名称</th>
<th>请求方法</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>获取装备信息</td>
<td><a href="#/open/userEquip">GET /open/userEquip</a></td>
<td>GET</td>
<td>获取装备信息</td>
<tr>
<tr>
<td>向别人索取装备</td>
<td><a href="#/open/askEquip">GET /open/askEquip</a></td>
<td>POST</td>
<td>向别人索取装备</td>
<tr>
<td>向别人赠送装备</td>
<td><a href="#/open/sendEquip">GET /open/sendEquip</a></td>
<td>POST</td>
<td>向别人赠送装备</td>
<tr>
</tbody>
</table>

<br/>
<a id="/open/userEquip" class="anchor" href="#/open/userEquip" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="25" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /open/userEquip 获取装备信息</h4>
<p>请求参数:</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>params</td>
<td>true</td>
<td>string</td>
<td>json字符串
uid： 要索要人的uid<br>
sign 为加密标识，算法为 md5(ak)<br>
time:当前时间戳</td>
</tr>
<tr>
<td>authorization</td>
<td>true</td>
<td>string</td>
<td>用户accesstoken,放在请求header头</td>

</tr>
</tbody>
</table>
<p>响应数据:</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>数据类型</th>
<th>描述</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td>equip_type_id</td>
<td>string</td>
<td>装备类型id</td>
<td>6</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>装备名称</td>
<td>M4A1</td>
</tr>
<tr>
<td>level</td>
<td>string</td>
<td>装备等级</td>
<td>1</td>
</tr>
<tr>
<td>point</td>
<td>int</td>
<td>单件可换积分</td>
<td>100</td>
</tr>

<tr>
<td>price</td>
<td>float</td>
<td>价格</td>
<td>100</td>
</tr>

<tr>
<td>img</td>
<td>string</td>
<td>装备图片</td>
<td>123.jpg</td>
</tr>

<tr>
<td>equip_parent:name</td>
<td>string</td>
<td>父类装备类别</td>
<td>步枪</td>
</tr>

<tr>
<td>equip_parent:image</td>
<td>string</td>
<td>父类装备图片</td>
<td>2.jpg</td>
</tr>

<tr>
<td>num</td>
<td>int</td>
<td>总数量</td>
<td>100</td>
</tr>

</tbody>
</table>
<p>data 说明:</p>
<pre><code>
{
    "code": 0,
    "data": {
        "currentPage": "1",
        "totalPage": 1,
        "data": [
            {
                "equip_type_id": 6,
                "name": "沙漠之鹰",
                "parent_id": 3,
                "level": 3,
                "point": "200.00",
                "price": "300.00",
                "max_level": 3,
                "img": "http://api.dib.gg/uploads/equips/_0007_M46.png",
                "equip_parent": {
                    "name": "手枪",
                    "image": "http://api.dib.gg/uploads/equips/_0007_M46.png"
                },
                "num": 2,
                "frozen_num": 0
            }
        ]
    },
    "msg": "操作成功"
}
</code></pre>

<br/>
<a id="/open/askEquip" class="anchor" href="#/open/askEquip" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="25" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /open/askEquip 向别人索取装备</h4>
<p>请求参数:</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>params</td>
<td>true</td>
<td>string</td>
<td>
json字符串<br>
示例格式：<br>  <code>{"steamuid":76561198098383554,"items":[{"E030603":1}],"sign":"7183e99ce3202c19397447cbfaa826d7","time":1542856855,"flag_code":"123"}</code>
<br>
steamuid： 要索要人的steamuiduid<br>
items: 要索要的装备信息，E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,冒号后面为装备的数量<br>
sign 为加密标识，算法为 md5(items属性的key:value字典排序拼接+ak+当前时间戳)<br>
time:当前时间戳<br>
flag_code:订单标识码，当订单成功或失败，用于回调验证
</td>
</tr>
<tr>
<td>authorization</td>
<td>true</td>
<td>string</td>
<td>用户accesstoken,放在请求header头</td>

</tr>
</tbody>
</table>

<p>data 说明:</p>
<pre><code>
{
    "code": 0,
    "data": {},
    "msg": "操作成功"
}
</code></pre>

<br/>
<a id="/open/sendEquip" class="anchor" href="#/open/sendEquip" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="25" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>POST /open/sendEquip 向别人赠送装备</h4>
<p>请求参数:</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>params</td>
<td>true</td>
<td>string</td>
<td>
json字符串<br>
示例格式：<br>  <code>{"steamuid":76561198098383554,"items":[{"E030603":2}],"time":1542451069,"sign":"40c4c14b0631721ac0c9e5aa77ae0eff","flag_code":"123"}</code>
<br>
steamuid： 要赠送人的steamuid<br>
items: 要赠送的装备信息，E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,冒号后面为装备的数量<br>
sign 为加密标识，算法为 md5(items属性的key:value字典排序拼接+ak+当前时间戳)<br>
time:当前时间戳<br>
flag_code:订单标识码，当订单成功或失败，用于回调验证
</td>
</tr>
<tr>
<td>authorization</td>
<td>true</td>
<td>string</td>
<td>用户accesstoken,放在请求header头</td>

</tr>
</tbody>
</table>

<p>data 说明:</p>
<pre><code>
{
    "code": 0,
    "data": {},
    "msg": "操作成功"
}
</code></pre>