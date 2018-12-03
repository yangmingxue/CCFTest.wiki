# 目录
#### 公共属性
#### 1.[发送消息](#发送消息)
#### 2.个人号发送消息
#### 3.给自己发送消s息
#### 4.上传微信号关注的公众号列表
#### 5.关注微信公众号
#### 6.个人号发送消息
#### 7.指定自由人发送消息
#### 8.潜行号发送群消息
#### 9.打包群发-经由群主
#### 10.打包群发
#### 14.由Slave发送群公告
……

------
## 公共属性
* 请求地址 ```qun-center.umeng100.com/open```
* 通用返回值`SunApiResponse` 
```
code:
msg:
data:
```

| 名称        | 必填           | 类型  | 说明   |
| ----------- |:-------------: | :-----:|:-----|
| weChatMsgType | 是 | Integer|发送内容的类型|
| content | 是 | String |内容，不为空且长度小于16000|
| addressList | 是 |String|目标的列表，群id或username|
| addressType | 是 |Integer |目标类型：1群，2好友|
|toUsernames|是|String|要@的人的username列表，必须是群内的人，`文本内容要包含@昵称 你好，昵称和你好之间后为特殊字符(char) 8197`|

## 发送消息
```
用途：指定机器人去发送群消息
```
#### Http调用 
地址 `send.do`
参数 
```
{
        "sunChat": {
                "weChatMsgType":1,
                "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
                "addressList":["5623719358@chatroom"],
                "addressType":1,
                "toUsernames":["w478980963"]
                    }
}
```
#### Dubbo调用
方法 `SunApiResponse send(SunChat sunChat)`
参数
```
{
        "sunChat": {
                "weChatMsgType":1,
                "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
                "addressList":["5623719358@chatroom"],
                "addressType":1,
                "toUsernames":["w478980963"]
                    }
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
sunChat为空或无效,{
    "code": -1,
    "msg": "Invalid sunChat obj"
}
```

## 2.个人号发送消息
```
用途：指定logicId个人号机器人去发送消息
```
#### Http调用 
地址 `sendByIndividual`
参数 
```
{
  "logicId": 9044,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
    "addressList": [
      "5162147909@chatroom"
    ],
    "addressType": 1
  }
}
```
#### Dubbo调用
方法 `SunApiResponse sendByIndividual(Integer logicId, SunChat sunChat);`
参数
```
{
  "logicId": 9044,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
    "addressList": [
      "5162147909@chatroom"
    ],
    "addressType": 1
  }
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
sunChat为空或无效,{
    "code": -1,
    "msg": "Invalid sunChat obj"
}    
```
## 3.发送聊天消息给自己
```
用途：发送聊天消息给自己
```
#### Http调用 
地址 `sendToItself`

参数 
```
{
  "logicId": 9000,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
    "addressList": [
      "wxid_tr6xk7l1v73y22"
    ],
    "addressType": 2
  }
}
```
#### Dubbo调用
方法 `SunApiResponse sendToItself(Integer logicId, SunChat sunChat)`
参数
```
{
  "logicId": 9000,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
    "addressList": [
      "wxid_tr6xk7l1v73y22"
    ],
    "addressType": 2
  }
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
 如果logicId>0、logicId查出的设备为空或设备不能够去执行任务都显示"abnormal robot."
```

## 4.上传微信号关注的公众号列表
```
用途：上传所查logicId对应微信号关注的公众号列表
```
#### Dubbo调用

方法 `SunApiResponse uploadFollowedOfficalAccounts(Integer logicId)`

参数
```
{
	"logicId": 9037
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
  logicId查出的设备为空,"No such logic id."
```

## 5.关注微信公众号
```
用途：指定目标机器人关注指定的微信公众号
```
#### Dubbo调用

方法 `SunApiResponse followOfficalAccount(Integer logicId, String officalAccountUsername)`

参数
```
{
	"logicId": 9037
	"officalAccountUsername": "跟谁学公众号"
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
  logicId查出的设备为空,"No such logic id."
```

## 6.个人号发送消息
```
用途：个人号logicId发送消息sunChat给好友,仅插入存在好友关系的目标任务
```
#### Http调用 
地址 `send2SingleBySpecify`
参数 
```
{
  "logicId": 9044,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "你家孩子今天写作业了吗？",
    "addressList": [
      "5162147909@chatroom"
    ],
    "addressType": 1
  }"packageId": null
}
```
#### Dubbo调用

方法 `SunApiResponse send2SingleBySpecify(Integer logicId, SunChat sunChat, Long packageId)`

参数
```
{
  "logicId": 9044,
  "sunChat": {
    "weChatMsgType": 1,
    "content": "你家孩子今天写作业了吗？",
    "addressList": [
      "5162147909@chatroom"
    ],
    "addressType": 1
  }"packageId": null
}
```
返回值

* 正常
```
{
    "code": 0,
    "msg": "success"
}
```
* 异常
```
logicId查出的设备为空,"No such logic id."
sunChat为空或无效,"Error: sunChat obj."
查出的设备不是线上机器人的status,"Invalid status logic id."
没有addressList指定的好友在redis和他的联系人里都没有,那"No valid friend's relation."
```

