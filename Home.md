>*账号开通及其他问题请联系万能的懂小姐：

>* 邮箱：bd@docloud.vip QQ：978174573

#### 变更日志
**2016-12-19**
1. 增加短时间内重复请求过滤，直接返回{"message":"查询中,请稍后再试","success":false,"errCode":"1014"}
2. 渠道可按车牌、查询城市分开配置数据权限

**2016-11-11**
1. 查询费用接口不再强制要求手机号
2. 新增获取token接口用于满足用户在下单界面才输入手机号的需求
3. 到店服务获取商家列表，返回参数增加分页总数、每页记录数、当前分页，输入参数增加pageSize用于测试环境测试。
4. 支持使用懂云支付页支付成功后跳转至合作方指定页面，跳转附加参数?orderId=

**2016-08-22**
第一版

#### 联调环境说明
*暂不提供测试环境*
* 正式地址：https://openapi.docloud.vip

#### 接口请求说明

- 字符集编码：UTF-8
- Content-type：application/json;charset=utf-8

#### 异常返回内容：

```json
{
    "success": false,
    "errCode": 1000,
    "message": "系统异常"
}
```
#### 公共参数
所有接口请求，不管GET还是POST请求都需要在URL后跟上以下参数：

|名称|类型|必传|描述|
|---|---|---|---|
|app_key|string|是|懂云分配给第三方的账号|
|timestamp|long|是|请求的UTC时间戳，单位毫秒|
|sign|string|是|签名|

示例：
```
https://openapi.docloud.vip/sign/test?city=1&name=demo&app_key=TEST&timestamp=1472031147156&sign=0222A1A6CBB75EE48F3746CC17982127
```