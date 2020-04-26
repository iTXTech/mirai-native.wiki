# Mirai Native API文档

目前为止，所有`Mirai Native`独有API都位于`CQP.dll`，将来可能改变位置。

`Mirai Native`独有API采用`__stdcall`方式导出，暂时采用酷Q风格传递复杂对象。

易语言支持 `Mirai Native Advance SDK`（建设中），见`epl-test\sdk.e`

## 二进制编码规则

基本同酷Q，二进制编码完成后进行Base64编码。

1. 编码String：`字符串长度(Short)+字符串(ByteArray)`
1. 编码数组：`数组元素数量(Short)+数组元素`

## APIs

### `isMiraiNative`

* 参数：无
* 返回值：`int32_t`，永远为1

### `mQuoteMessage`

* 参数：

1. `int32_t plugin_id` Native插件ID，启动时分配
1. `int32_t msg_id` 需要引用的消息ID
1. `const char* msg` 需要发送的消息

* 返回值：`int32_t`，发送后的消息ID

### `mForwardMessage`

* 参数：

1. `int32_t plugin_id` Native插件ID，启动时分配
1. `int32_t type` 消息发送对象类型，0为好友，1为群
1. `int64_t id` 好友或群ID
1. `const char* strategy` 发送策略，见下文，可为空
1. `const char* msg` 转发消息体，见下文

* 返回值：`int32_t`，发送后的消息ID

* 发送策略编码规则：

|名称|类型|描述|
|--|--|--|
|Title|String|标题|
|Brief|String|显示在消息列表中的预览|
|Source|String|目前未发现在哪能显示|
|Summary|String|显示在卡片底部|
|Preview|StringArray|显示在卡片 body 中, 只会显示 sequence 前四个元素|

* 消息体编码规则

|名称|类型|描述|
|--|--|--|
|消息体|MessageArray|见下文具体编码|

* `Message`编码

|名称|类型|描述|
|--|--|--|
|发送者|Long|发送者QQ号，0时为bot自己|
|名称|String|发送者QQ名称，为空时：如果发送到群时为群名片，为好友时为好友备注|
|发送时间|Long|为空时会自动从前往后排序|
|消息|String|支持CQ码的消息，如果不发送到群时，At消息请用纯文本|
