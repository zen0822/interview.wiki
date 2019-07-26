# 文件上传以FORM表单POST的方式上传，图片用base64编码，请求方式如下：

### 接口请求方式：POST

### 接口请求URL：{$API_DOMAIN}/image/upload

### 接口请求参数：

|参数|是否必填|类型|说明|
|:-|:-|:-|:-|
|upload_file|是|file|表单名称，固定填upload_file|
|generate_thumb|否|int|是否生成缩略图0否1是|

#### 响应：

|参数	|类型	|说明|
|:-|:-|:-|
|code	|int	|0成功，其它失败|
|msg	|string	|成功时返回success，失败返回失败信息|
|data	|array	|成功返回正确数据|
|---url	|string	|返回图片相对路径URL|


