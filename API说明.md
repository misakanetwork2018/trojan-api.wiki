该项目提供一个 Gin HTTP 服务器，因此向服务器发起指定请求可以代理操作trojan-go的API，这也是本项目的目的

## 添加用户
- 路径: /add
- 方法: POST
- 参数如下

| 参数名      | 类型     | 是否必须     | 说明     |
| ---------- | :-----------:  | :-----------: | ----------- |
| pass     | string     | 是     | 密码     |
| id     | int     | 否     | ID号，方便对接网站业务     |
| ip_limit | int | 是 | 限制客户端IP连接数 |
| upload_speed_limit | int | 是 | 限制上传速度 |
| download_speed_limit | int | 是 | 限制下载速度 |

- 返回值示例
```
{
    "msg": "",
    "success": true
}
```

## 删除用户
- 路径: /del
- 方法: POST
- 参数如下

| 参数名      | 类型     | 是否必须     | 说明     |
| ---------- | :-----------:  | :-----------: | ----------- |
| pass     | string     | 否     | 密码     |
| id     | int     | 否     | ID号     |

**注意：pass和id必须提供其中一个**

- 返回值示例
```
{
    "msg": "",
    "success": true,
    "transfer": {
        "upload": 0,
        "download": 0
    }
}
```
**特别说明：每次删除端口时都会返回最后一次递增流量，且流量会被重置，因此执行流量统计时请务必调用该接口然后重建端口**

## 修改用户（不支持直接修改密码，修改密码请重建端口）
- 路径: /user
- 方法: POST
- 参数如下

| 参数名      | 类型     | 是否必须     | 说明     |
| ---------- | :-----------:  | :-----------: | ----------- |
| pass     | string     | 否     | 密码     |
| id     | int     | 否     | ID号     |
| ip_limit | int | 是 | 限制客户端IP连接数 |
| upload_speed_limit | int | 是 | 限制上传速度 |
| download_speed_limit | int | 是 | 限制下载速度 |

**注意：pass和id必须提供其中一个**

- 返回值示例
```
{
    "msg": "",
    "success": true
}
```

## 用户列表
- 路径: /list
- 方法: GET
- 返回值示例
```
{
    "data": [
        {
            "id": 1,
            "target_hash": "f8cdb04495ded47615258f9dc6a3f4707fd2405434fefc3cbf4ef4e6",
            "upload_traffic": 0,
            "download_traffic": 0,
            "upload_speed": 0,
            "download_speed": 0,
            "upload_speed_limit": 0,
            "download_speed_limit": 30000,
            "ip_limit": 3
        }
    ],
    "success": true
}
```
**特别说明：通过该接口获取的流量为递增流量，但建议一段时间后重建端口以真正重置流量。**

## 获取用户信息
- 路径: /user
- 方法: GET
- 参数如下

| 参数名      | 类型     | 是否必须     | 说明     |
| ---------- | :-----------:  | :-----------: | ----------- |
| pass     | string     | 否     | 密码     |
| id     | int     | 否     | ID号     |

**注意：pass和id必须提供其中一个**

- 返回值示例
```
{
    "data": {
        "id": 1,
        "target_hash": "f8cdb04495ded47615258f9dc6a3f4707fd2405434fefc3cbf4ef4e6",
        "upload_traffic": 0,
        "download_traffic": 0,
        "upload_speed": 0,
        "download_speed": 0,
        "upload_speed_limit": 0,
        "download_speed_limit": 30000,
        "ip_limit": 3
    },
    "msg": "",
    "success": true
}
```
**特别说明：通过该接口获取的流量为递增流量，但建议一段时间后重建端口以真正重置流量。**

## 服务器信息
- 路径: /status
- 方法: GET
- 返回值示例
```
{
    "data": {
        "loadavg": "0.05 0.14 0.18 1/679 3878",
        "uptime": "2209.95"
    },
    "success": true
}
```
传统艺能了，这个没什么好说的