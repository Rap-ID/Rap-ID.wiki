WiAuth Windows API文档
=====

Version: `v0.3-draft-EN_US`

Draftsman: coderfox

Reviewer: coderfox

请求方式
-----

1. URL Protocol

URL Protocol
-----

### Definition

The program have registered a URL Protocol of `wiauth://`.

### 请求流程

1. 链接到URL Protocol页面
2. WiAuth进行授权
3. WiAuth打开指定回调的页面

### URL

页面的URL应当形如：

```
wiauth://authorize/CALLBACK
```

#### 说明

`CALLBACK`为回调页面的URL经过URL Encode的结果。

执行回调时WiAuth会将`token`附加在`CALLBACK`后。如果授权出现问题，回复的token将为`ERROR`

#### 示例

打开的URL应当形如：

```
wiauth://authorize/http%3a%2f%2fcotr.me%2fwiauth-callback.html%3ftoken%3d
```

而WiAuth打开的回调页为：

```
http://cotr.me/wiauth-callback.html?token=aj5b1s02eokusotu0ej0l9c5m1
```
