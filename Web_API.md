Rap-ID Web API Document
=====

/api/reg
-----

`POST`Registry a user.

### 参数

|类型|名称|说明|必填|
|-|-|-|-|
|string|username|username|*|
|string|password|password|*|

### 返回

`JSON`

```
{
    "data" : 0,
    "error" : {
        "id" : 0,
        "msg" : "OK"
    }
}
```

|XPath|类型|说明|
|-|-|-|
|/data|int|0 represents ok.|
|/error|object|See error referrence.|

/api/login
-----

`POST`Login.

### 参数

|类型|名称|说明|必填|
|-|-|-|-|
|string|username|username|*|
|string|password|password|*|
|string|iccid|ICCID||

### 返回

`JSON`

```
{
    "data" : "420e57b017066b44e05ea1577f6e2e12",
    "error" : {
        "id" : 0,
        "msg" : "OK"
    }
}
```

|XPath|类型|说明|
|-|-|-|
|/data|string|token|
|/error|object|See error referrence.|

/api/info
-----

`GET`获取信息。

### 参数

|类型|名称|说明|必填|
|-|-|-|-|
|string|token|token|*|

### 返回

`JSON`

```
{
    "data" : {
        "uid" : 1,
        "username" : "foobar",
        "identity" : {
            "name" : "赵四",
            "identity" : "21010119491001001X",
        }
    },
    "error" : {
        "id" : 0,
        "msg" : "OK"
    }
}
```

|XPath|类型|说明|
|-|-|-|
|/data|object|用户信息|
|/data/uid|int|UID|
|/data/username|string|用户名|
|/data/identity|object|实名信息|
|/data/identity/name|string|真实姓名|
|/data/identity/identity|string|身份证号码|
|/error|object|See error referrence.|
