# 批量删除频道	

### 接口描述

```
1、批量删除直播频道
2、如果响应失败，则表示全部频道都失败，不会有部份成功、部份失败的结果
3、（timestamp, appId）参与sign签名，并和sign一起通过url传递，请求体参数不参与签名，通过post请求体传递【请设置请求头contentType:application/json】
4、接口支持https协议
```

### 接口URL

```
http://api.polyv.net/live/v3/channel/basic/batch-delete
```

<a href="/req.html?api=http://api.polyv.net/live/v3/channel/basic/batch-delete" target="_blank">在线API调用</a>

### 请求方式

```
POST
```

### 接口约束

1、接口同时支持HTTP 、HTTPS ，建议使用HTTPS 确保接口安全，接口调用有频率限制，[详细请查看](/live/api/limit)

### 请求参数描述

| 参数名 | 必选 | 类型 | 说明 |
| --- | --- | --- | --- |
| appId     | true | String | 账号appId【详见[获取密钥](/live/api/getSecretKey)】 |
| timestamp | true | Long | 当前13位毫秒级时间戳，3分钟内有效 |
| sign      | true | String | 签名，为32位大写的MD5值,<code style="color:red">生成签名的appSecret密钥作为通信数据安全的关键信息，严禁保存在客户端直接使用，所有API都必须通过客户自己服务器中转调用POLYV服务器获取响应数据</code>【详见[签名生成规则](/live/api/buildSign)】 |

### 请求体参数描述

| 参数名 | 必选 | 类型 | 说明 |
| --- | --- | --- | --- |
| channelIds    | true | String[] | 请求体参数，频道号列表，每次最多删除100个频道， 必须放在请求体中 |

### 示例
```requestUrl
http://api.polyv.net/live/v3/channel/basic/batch-delete?appId=frlr1zazn3&sign=73B3F3701C5F80B1002BA598B61DA3E7&timestamp=1621840275897
```

请求体参数
```json
{
  "channelIds": [
    2306561,
    2306565
  ]
}
```

### 响应参数描述

| 参数名  | 类型 | 说明 |
| ---  | --- | --- |
| code  | Integer | 响应状态码，200为成功返回，非200为失败【详见[全局错误说明](/live/api/errorInfo)】 |
| status | String | 响应状态文本信息 |
| message  | String | 响应描述信息，当code为400或者500的时候，辅助描述错误原因 |
| data | String | 请求成功时为true，请求失败为空字符串|

### Java请求示例

快速接入基础代码请<span style="color:red">下载相关依赖源码</span>， <a href="/third_res/util.zip" target="_blank">点击下载源代码</a>  ,下载后加入到自己的源码工程中即可。测试用例中的**HttpUtil.java 和 LiveSignUtil.java** 都包含在下载文件中。
> 强烈建议您使用[直播Java SDK](/live/java/)完成API的功能对接，直播Java SDK 对API调用逻辑、异常处理、数据签名、HTTP请求线程池进行了统一封装和优化。

```java
private static final Logger log = LoggerFactory.getLogger(ChannelOperateTest.class);
/**
 * 批量删除频道
 * @throws IOException
 */
@Test
public void testBatchDeleteChannels() throws IOException, NoSuchAlgorithmException {
    //公共参数,填写自己的实际参数
    String appId=super.appId;
    String appSecret=super.appSecret;
    String userId = super.userId;
    String timestamp=String.valueOf(System.currentTimeMillis());
    //业务参数
    String body = "{\"channelIds\":[2306561,2306565]}";
    String url = "http://api.polyv.net/live/v3/channel/basic/batch-delete";
    //http 调用逻辑
    Map<String,String> requestMap = new HashMap<>();
    requestMap.put("appId", appId);
    requestMap.put("timestamp",timestamp);
    requestMap.put("sign",LiveSignUtil.getSign(requestMap, appSecret));
    url = HttpUtil.appendUrl(url, requestMap);
    String response = HttpUtil.postJsonBody(url, body ,null);
    log.info("测试批量删除频道接口返回值：{}",response);
    //do somethings
}
```

### 响应示例
系统全局错误说明详见[全局错误说明](/live/api/errorInfo)

成功示例

```json
{
	"code": 200,
	"status": "success",
	"message": "",
	"data": true
}
```

异常示例

```json
{
    "code": 400,
    "status": "error",
    "message": "invalid signature.",
    "data": ""
}
```