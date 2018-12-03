# 目录
#### 公共属性
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
#### 1.[发送消息](#发送消息)[](#)
#### 2.[个人号发送消息](#个人号发送消息)
#### 3.[发送聊天消息给自己](#发送聊天消息给自己)
#### 4.[上传微信号关注的公众号列表](#上传微信号关注的公众号列表)
#### 5.[关注微信公众号](#关注微信公众号)
#### 6.[个人号发送消息](#个人号发送消息)
#### 7.[指定自由人发送消息](#指定自由人发送消息)
#### 8.[潜行号发送群消息](#潜行号发送群消息)
#### 9.[](#)打包群发-经由群主
#### 10.[](#)打包群发
#### 11.[](#)
#### 12.[](#)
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
## 个人号发送消息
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
## 发送聊天消息给自己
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

## 7.指定自由人发送消息
```
用途：指定自由人类型机器人logicId去发送群消息sunChat
```
#### Http调用 
地址 `sendBySpecifyFree`
参数 
```
{  
    "logicId": 11,
    "sunChat": {
        "weChatMsgType": 1,
        "content": "自由人说的内容**********************************！",
        "addressList": ["5623719358@chatroom"],
        "addressType": 1,
        "toUsernames":["w478980963","w13684650112"]
    }
}
```
#### Dubbo调用
方法 `SunApiResponse sendBySpecifyFree(Integer logicId, SunChat sunChat)`
参数
```
{   
    "logicId": 11,
    "sunChat": {
        "weChatMsgType": 1,
        "content": "自由人说的内容**********************************！"，
        "addressList": ["5162147909@chatroom"],
        "addressType": 1,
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
logicId不是自由人类型的机器人,{
    "code": -1,
    "msg": "Unspport role.""
}
```

## 8.潜行号发送群消息
```
用途：潜行号发送群消息,存在潜行号则随机选择一个潜行号发送sunChat聊天消息,
这里仅取addressList的第一个地址进行处理
```
#### Http调用 
地址 `sendByProwl`
参数 
```
{
    "sunChat": {
        "weChatMsgType": 1,
        "content": "潜行号说的内容**************************"，
        "addressList": ["5162147909@chatroom"],
        "addressType": 1,
        "toUsernames":["w478980963"]
    }
}
```
#### Dubbo调用
方法 `SunApiResponse sendByProwl(SunChat sunChat)`
参数
```
{    
    "sunChat": {
        "weChatMsgType": 1,
        "content": "潜行号说的内容**************************"，
        "addressList": ["5162147909@chatroom"],
        "addressType": 1,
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
sunChat为空或无效，"Error: sunChat obj."
```
## 9.打包群发-经由群主
```
用途：发送多个内容到指定群，都要经由群主
```
#### Http调用 

地址 `batchSendViaMaster`

参数 
``` 
{
  "sunChatList": [
    {
      "weChatMsgType": 1,
      "content": " 刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "5162147909@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    },
    {
      "weChatMsgType": 1,
      "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "12753136616@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    }
  ],
  "packageId": 1939
}
```
#### Dubbo调用

方法 `SunApiResponse batchSendViaMaster(List<SunChat> sunChatList, Long packageId)`

参数
```
{
{
  "sunChatList": [
    {
      "weChatMsgType": 1,
      "content": " 刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "5162147909@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    },
    {
      "weChatMsgType": 1,
      "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "12753136616@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    }
  ],
  "packageId": 1939
}
```
返回值
 
* 正常
```
{
    "code": 0,
    "msg": "success",
    "data": 1939
}
```
* 异常

## 10.打包群发
```
用途：将多个内容发送给指定群 packageId用来显示发送任务进度
```
#### Http调用 
地址 `batchSend`
参数 
``` 
{
  "sunChatList": [
    {
      "weChatMsgType": 1,
      "content": " 刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "5162147909@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    },
    {
      "weChatMsgType": 1,
      "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "12753136616@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    }
  ],
  "packageId": 1939
}
```
#### Dubbo调用
方法 
`SunApiResponse batchSend(List<SunChat> sunChatList, Long packageId);`
参数
```
{
  "sunChatList": [
    {
      "weChatMsgType": 1,
      "content": " 刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "5162147909@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    },
    {
      "weChatMsgType": 1,
      "content": "刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
      "addressList": [
        "12753136616@chatroom"
      ],
      "addressType": 1,
      "toUsernames": [
        "w4789809633"
      ]
    }
  ],
  "packageId": 1939
}
```
返回值 

* 正常
* 异常

## 11.打包群发-经由群主
```
用途：打包群发-经由群主
```
#### Http调用 

地址 `batchSendViaMaster`

参数 
```
{    
        "sunChatList": [{
	           "weChatMsgType": 1,
	           "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	          "addressList": ["5162147909@chatroom"],
	          "addressType": 1
                    }],
        "packageId": 1936
}
```
#### Dubbo调用

方法 `SunApiResponse batchSendViaMaster(List<SunChat> sunChatList, Long packageId)`

参数
```
{    
        "sunChatList": [{
	           "weChatMsgType": 1,
	           "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	          "addressList": ["5162147909@chatroom"],
	          "addressType": 1
                    }],
        "packageId": 1936
}
```
返回值 

* 正常
* 异常

## 12.修改群公告
```
用途：修改指定群列表中各群公告
```
#### Http调用 

地址 `alterChatroomNotice`

参数 
```
{    
        "content": "刚刚进来的家长，请按要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
        "addressList": ["5162147909@chatroom","5162147908@chatroom","5162147907@chatroom"]
}
```
#### Dubbo调用

方法 `SunApiResponse alterChatroomNotice(String content, List<String> chatroomList)`

参数
```
{    
        "content": "刚刚进来的家长，请按要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	    "addressList": ["5162147909@chatroom","5162147908@chatroom","5162147907@chatroom"]
}
```
返回值 

* 正常
* 异常
```
  （1）chatroomList为空，"Empty chatroom list."
  （2）content为空或者内容长度大于等于2100，"Error: notice content."
```

## 13.批量修改群公告
```
用途：批量修改指定群列表中各群公告
```
#### Http调用 

地址 `batchAlterChatroomNotice`

参数 
```    
{
  "content": "进来的家长，请按要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
  "addressList": [
    "5162147907@chatroom",
    "5162147908@chatroom",
    "5162147909@chatroom"
  ],
  "packageId": 280757406043303936
}
```
#### Dubbo调用
方法 `SunApiResponse batchAlterChatroomNotice(String content, List<String> chatroomList, Long packageId)`
参数
| 名称        | 必填           | 类型  | 说明   |
| :-----------: |:-------------: | :-----:|:-----:|
| content | 是 | String|群公告内容|
| chatroomList | 是 | String |群队列|
| packageId  | 是  | Long |用于显示任务发送的id|
```
{
  "content": "进来的家长，请按要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
  "addressList": [
    "5162147907@chatroom",
    "5162147908@chatroom",
    "5162147909@chatroom"
  ],
  "packageId": 280757406043303936
}
```
返回值 

* 正常
* 异常
```
  （1）chatroomList为空，"Empty chatroom list.")
  （2）content为空或者内容长度大于等于2100，"Error: notice content."
```

## 14.由Slave发送群公告
```
说明:由Slave机器人发送群公告到指定的群列表

```
#### Http调用 

地址 `alterChatroomNoticeBySlave`

参数 
```
{    
   "sunChat": {
		"weChatMsgType": 1,
		"content": "你家孩子今天写作业了吗？",
		"addressList": ["5162147909@chatroom"],
		"addressType": 1
	}
}
```
#### Dubbo调用

方法 `SunApiResponse alterChatroomNoticeBySlave(String content, List<String> chatroomList)`

参数
```
{    
        "sunChat": {
	           "weChatMsgType": 1,
	           "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	          "addressList": ["5162147909@chatroom"],
	          "addressType": 1
                    }
}
```
返回值 

* 正常
* 异常
```
   （1）chatroomList为空，"Empty chatroom list."
   （2）content为空或者内容长度大于等于2100，"Error: notice content."
```

## 15.批量由Slave发送群公告
```
批量由Slave发送群公告到指定的群列表

```
#### Http调用 

地址 `batchAlterChatroomNoticeBySlave`

参数 
```
{    
   "sunChat": {
		"weChatMsgType": 1,
		"content": "你家孩子今天写作业了吗？",
		"addressList": ["5162147909@chatroom"],
		"addressType": 1
	}
}
```
#### Dubbo调用

方法 `SunApiResponse batchAlterChatroomNoticeBySlave(String content, List<String> chatroomList, Long packageId)`

参数
```
{    
        "sunChat": {
	           "weChatMsgType": 1,
	           "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	          "addressList": ["5162147909@chatroom"],
	          "addressType": 1
                    }
}
```
返回值 

* 正常
* 异常

## 16.修改机器人在群内昵称
```
用途：修改机器人在群内昵称
  第一个是master的新昵称，第二个是slave的新昵称（也可以不修改slave）
```
#### Http调用 

地址 `alterSelfDisplayName`

参数 

```
{    
     "names":["郑老师","冯老师"],
     "chatroomList":["5674942007@chatroom"] 
}
```
#### Dubbo调用

方法 `SunApiResponse alterSelfDisplayName(String[] names, List<String> chatroomList)`

参数

| 名称        | 必填           | 类型  | 说明   |
| ----------- |:-------------: | -----:|-----:|
| names | 是 | String|昵称（master或slave）|
| chatroomList | 是 | String |群列表|
```
{    
     "names":["郑老师","冯老师"],
     "chatroomList":["5674942007@chatroom"] 
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
name或chatroomList为空 ,result[{"code":-1,"msg":"Empty param."}]
```


## 17.修改群名称
```
用途：修改指定群列表的群名称（Emoji替换为2个汉字）
```
#### Http调用 

地址 `alterChatroomName`

参数 
```
{    "content":"初一古诗词学习22班",
     "chatroomList": ["11682133143@chatroom"]]
}
```
#### Dubbo调用

方法 `SunApiResponse alterChatroomName(String content, List<String> chatroomList)`

| 名称        | 必填           | 类型  | 说明   |
| :-----------: |:-------------: | :-----:|:-----:|
| content | 是 | String|修改的新群名字|
| chatroomList | 是 | String |要修改的群列表|

参数

```
{   
     "content":"初一古诗词学习22班",
     "chatroomList": ["11682133143@chatroom"]]
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
chatroomList为空,result[{"code":-1,"msg":"Empty chatroom list."}]
content无效,名字为空或是名字字节数大于32，Emoji替换为2个汉字）     
result[{"code":-1,"msg":"Error: name."}]
获取群为空或者不是能取任务的机器人或不是master机器人，"Owner is not valid master."
群主不在此群内，"Wrong data, roomowner does not in member list.");
        
```

## 18.踢人，会过滤踢可用机器人的请求
```
用途：踢人，仅踢非机器人或非可用机器人
```
#### Http调用 

地址 `kickSomeBody`

参数 
```
{    
   "username":"wxid_6u0t06k4dh9u21",
   "chatroom":"4572340995@chatroom"
}
```
#### Dubbo调用

方法 `SunApiResponse kickSomeBody(String username, String chatroom)`

参数

| 名称        | 必填           | 类型  | 说明   |
| ----------- |:-------------: | -----:|-----:|
| username | 是 | String|要被踢出群的人微信号|
| chatroom | 是 | String |踢人的群号|
```
{    
   "username":"wxid_6u0t06k4dh9u21",
   "chatroom":"4572340995@chatroom"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success","data":1}]
```
* 异常
```
username或chatroom为空     result[{"code":-1,"msg":"parm Error."}]
chatroom里面找不到群主      result[{"code":-1,"msg":"Can't find chatroom."}]
这个群里的群主可能不是机器人或这不是线上机器人的状态 result[{"code":-1,"msg":"Roomowner isn't an available robot."}]
```

## 19.批量踢人，不会过滤踢可用机器人的请求
```
用途：批量踢人，不会过滤踢可用机器人的请求，可用机器人也踢
```
#### Http调用 
地址 `kickMembers`
参数 
```
{    
     "usernameList":"wxid_b461wje4zur822",
     "chatroom":"12097987087@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse kickMembers(List<String> usernameList, String chatroom)`
参数
| 名称        | 必填           | 类型  | 说明   |
|:-----------: |:-------------: | :-----:|:-----:|
| usernameList | 是 | String|要被踢出群的人微信号列表|
| chatroom | 是 | String |要踢多人的群号|
```
{    
     "usernameList":["wxid_b461wje4zur822","wxid_6u0t06k4dh9u21"],
     "chatroom":"12097987087@chatroom"
}
```
返回值

* 正常
* 异常
```
usernameList为空     result[{"code":-1,"msg":"Username list is empty."}]
chatroom为空         result[{"code":-1,"msg":"Can't find chatroom."}]
这个群里的群主可能不是机器人或这不是线上机器人的状态                     
result[{"code":-1,"msg":"Roomowner isn\u0027t an available robot."}]
```

## 20.转让群主
```
用途：更换目标群的群主，机器人将群主身份转让给目标人
```
#### Http调用 
地址 `transferOwner`
参数 
```
{    
        "username":"wxid_70u2tnmo0yx122",
        "chatroom":"8560353577@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse transferOwner(String username, String chatroom)`
参数
|名称      |必填    |类型    |说明    |
|:-------:|:------:|:-----:|:-----:|
|username |是      |String |要转让给的目标人的username|
|chatroom |是      |String |String|要转让的目标群|
```
{    
        "username":"wxid_70u2tnmo0yx122",
        "chatroom":"8560353577@chatroom"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success","data":1}]
```
* 异常
```
username为空 或 chatroom为空  
result[{"code":-1,"msg":"parm Error"}]
```
## 21.管理群
```
用途：进行群管理,目标群要被被U群(unit是U群的管理账号)管理。过程是首先判断chatroom和unit是否有效,还有频率控制器控制 manage方法的调用频率，在45秒之内的再次mannage请求会被忽略。判断xLogicId机器人是否存在，存在后拉一个Master机器人入群，在群内能被管理，存在Master不存在Slave机器人的情况下， 为目标群拉入一个Slave机器人。
```
#### Http调用 
地址 `manage`
参数 
```
{ 
        "chatroom":"12001119204@chatroom",
        "xLogicId":1904,
        "unit":175
}
```
#### Dubbo调用

方法 `SunApiResponse manage(String chatroom, Integer xLogicId, Integer unit)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| chatroom | 是 | String|目标群|
| xLogicId | 是 | Integer |群中x机器人|
| unit | 是 | Integer |客户单元|
```
{ 
        "chatroom":"12001119204@chatroom",
        "xLogicId":1904,
        "unit":175
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
chatroom和unit要有效，即chatroom不为空、以“@chatroom”结尾,unit不为空并且大于0
result[{"code":-1,"msg":"parm Error"}]
xLogicId不能为空或者角色类型不是X机器人角色，否则
result[{"code":-1,"msg":"x 机器人不存在"}] 
```
## 22.群内提示
```
用途:由x机器人向目标群内发送群内提示
```
#### Http调用 
地址 `prompt`
参数 
```
{    
   "prompt":"10338137528@chatroom",
   "xLogicId":1904,
   "content":"绑定码需群主发送才能生效。"
}
```
#### Dubbo调用
方法 `SunApiResponse prompt(String chatroom, Integer xLogicId, String content)`
参数
| 名称    | 必填           | 类型  | 说明   |
| :------- :|:-------------: | :-----:|:-----:|
| chatroom | 是 | String|目标群|
| xLogicId | 是 | Integer |群中x机器人|
| content | 是 | String |提示中的内容|
``` 
{    
    "prompt":"10338137528@chatroom",
    "xLogicId":1904,
    "content":"绑定码需群主发送才能生效。"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
chatroom和unit要有效，content不为空、以“@chatroom”结尾,content不为空
result[{"code":-1,"msg":"parm Error"}]
```
## 23.群状态查询
```
用途：群状态查询,是否有Master或slave管理该群，返回群的状态映射Map<String, Integer>
群号，和群状态
```
#### Http调用 

地址 `status`

参数 
```
{    
     "chatroomList": ["5162147909@chatroom","5162147945@chatroom"]
}
```
#### Dubbo调用
方法 `SunApiResponse status(List<String> chatroomList)`
参数
| 名称        | 必填           | 类型  | 说明   |
|:-------------:|:-------------:|:-----:|:-----:|
| chatroomList | 是 | String|要查询的群列表|
```
{       
    "chatroomList": ["5162147909@chatroom","5162147945@chatroom"]
}
```
返回值 

* 正常
```
{
    "code": 0,
    "msg": "success",
    "data": {
        "5162147945@chatroom": 0,
        "5162147909@chatroom": 0
    }
}
```
* 异常

## 24.群状态查询
```
用途：群状态查询
```
#### Http调用 

地址 `chatroomStatus`

参数 
```
{    
 "chatroomList": ["5162147909@chatroom","5162147945@chatroom"]
}
```
#### Dubbo调用

方法 `SunApiResponse chatroomStatus(List<String> chatroomList)`

参数
```
{    
 "chatroomList": ["5162147909@chatroom","5162147945@chatroom"]
}
```
返回值 

* 正常
* 异常


## 25.取消管理
```
用途：取消指定群的管理，查出本群中的所有机器人，然后都退群
```
#### Http调用 

地址 `liberate`

参数 
```
{
    "addressList": "5162147909@chatroom"
}
```
#### Dubbo调用

方法 `SunApiResponse liberate(String chatroom)`

参数
```
{    
    "addressList": "5162147909@chatroom"
}
```
返回值 

* 正常
* 异常

## 26.释放群内个人号
```
说明：释放群内个人号,取消指定群的管理，查出本群中的所有个人号机器人，然后都退群
```
#### Http调用 

地址 `liberateIndividual`

参数 
```
{    
   "sunChat": {
		"weChatMsgType": 1,
		"content": "你家孩子今天写作业了吗？",
		"addressList": ["5162147909@chatroom"],
		"addressType": 1
	}
}
```
#### Dubbo调用

方法 `SunApiResponse liberateIndividual(String chatroom)`

参数
```
{    
        "sunChat": {
	           "weChatMsgType": 1,
	           "content": "@昆仑山上一根草 @mei @回味过去 @崔丽萍 @冰糖葫芦 @苏子魁 @丹菊 @巍 @猫猫  刚刚进来的家长，请按以上要求转发哈！规定时间未完成审核任务的，将无法留群学习，遗憾孩子失去学习机会！",
	          "addressList": ["5162147909@chatroom"],
	          "addressType": 1
                    }
}
```
返回值 

* 正常
* 异常

--------
## 27.获取群信息
```
用途：获取群信息
```
#### Http调用 

地址 `queryChatroomInfo`

参数 
#### Dubbo调用

方法 ` SunApiResponse queryChatroomInfo(List<String> chatroomList, QueryCondition condition);
`

参数
| 名称        | 必填           | 类型  | 说明   |
| ----------- |:-------------: | -----:|-----:|
| chatroomList | 是 | String|要转让给的目标人的username|
| condition | 是 | String |要转让的目标群|

返回值 

* 正常
* 异常
```
chatroomList为空，"Empty chatroom list."
```

## 28.获取群二维码
```
用途：获得目标群的二维码 返回Map<String, ChatroomQrcode>.
```
#### Http调用 

地址 `queryChatroomQrcode`

参数 
```
{    
    "chatroomList":["11691131410@chatroom"]
}
```
#### Dubbo调用

方法 `SunApiResponse queryChatroomQrcode(Collection<String> chatroomList)`

参数
```
{    
    "chatroomList":["11691131410@chatroom"]
}

```
返回值 

* 正常
```
result[{"code":0,"msg":"success",
    "data": {
    "chatroom": "11691131410@chatroom",
    "mQrcode": {
      "qrcodeUrl": "http://file.gsxservice.com/stormEarth/robotFiles/qrCode/11691131410_1542203780_2862.png",
      "chatroomName": "11691131410@chatroom",
      "username": "wxid_jqvcptgh5ebt12",
      "createTime": 1542203780
    },
    "sQrcode": {
      "qrcodeUrl": "http://file.gsxservice.com/stormEarth/robotFiles/qrCode/11691131410_1542203764_21872.png",
      "chatroomName": "11691131410@chatroom",
      "username": "wxid_trp3myixro7c22",
      "createTime": 1542203764
    }
  }
}
]}]
```
* 异常


## 29.停用群二维码
```
用途：停用目标群的二维码
```
#### Http调用 

地址 `discardChatroomQrcode`

参数 
```
{    
    "chatroomList":["11691131410@chatroom"]
}
```
#### Dubbo调用

方法 `SunApiResponse discardChatroomQrcode(String chatroom, String content);`

参数
```
{    
    "chatroomList":["11691131410@chatroom"]
}

```
返回值 

* 正常
* 异常


## 30.获取群名称
```
用途：根据群号，获得指定群的群名称
```
#### Http调用 

地址 `queryChatroomNickname`

参数 
```
{    
"chatroomList"[
    "5460049659@chatroom"
  ]
}
```
#### Dubbo调用

方法 `SunApiResponse queryChatroomNickname(List<String> chatroomList)`

参数
```
{    
"chatroomList"[
    "5460049659@chatroom"
  ]
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data": {
      "5460049659@chatroom": "10.23胡涛老师精品公开课5班"
    }
  }
]
```
* 异常

## 31.获取群成员数
```
用途：获取指定群的群成员数
```
#### Http调用 

地址 `queryChatrommMemberCount`

参数 
```
{    
    "chatroomList":[7622198199@chatroom, 7852196099@chatroom]
}
```
#### Dubbo调用

方法 `SunApiResponse queryChatrommMemberCount(List<String> chatroomList)`

参数
```
{    
    "chatroomList":[7622198199@chatroom, 7852196099@chatroom]
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data": {
      "7622198199@chatroom": 23,
      "7852196099@chatroom": 299
    }
  }
]
```
* 异常

## 32.获取用户信息
```
用途：获取指定用户信息
```
#### Http调用 

地址 `queryFriendInfo`

参数 
```
{    
    usernameList :["wxid_j16zh37v5j1m22"]
}
```
#### Dubbo调用

方法 ` SunApiResponse queryFriendInfo(List<String> usernameList)`

参数
```
{    
    usernameList :["wxid_j16zh37v5j1m22"]
}
```
返回值 

* 正常
```
result[
    {
      "code": 0,
      "msg": "success",
      "data": {
        "wxid_j16zh37v5j1m22": {
          "chatroomName": "8528345593@chatroom",
          "username": "wxid_j16zh37v5j1m22",
          "nicknameInChatroom": "李凯博妈妈"
        }
      }
    }
  ]
```
* 异常


## 33.获取群维度的用户信息
```
用途：获取目标用户在指定群中的关系，群-微信号-在群内的昵称
```
#### Http调用 

地址 `queryUsernameChatroomInfo`

参数 
```
{
  {
    "left": "8839012034@chatroom",
    "right": [
      "wxid_tr6xk7l1v73y22"
    ]
  },
  {
    "left": "4838523062@chatroom",
    "right": [
      "wxid_7oe3ppt12x2v22"
    ]
  }
}
```
#### Dubbo调用

方法 ` SunApiResponse queryUsernameChatroomInfo(String chatroom, List<String> usernameList)`

参数
```
{
  {
    "left": "8839012034@chatroom",
    "right": [
      "wxid_tr6xk7l1v73y22"
    ]
  },
  {
    "left": "4838523062@chatroom",
    "right": [
      "wxid_7oe3ppt12x2v22"
    ]
  }
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data": {
      "8839012034@chatroom": {
        
      },
      "4838523062@chatroom": {
        
      }
    }
  }
]
```
* 异常


## 34.获取用户在群中的信息
```
用途：查找目标微信号在目标群中的信息，返回微信所在群名称-微信号-和微信在此群的昵称。
```
#### Http调用 

地址 `queryUsernameChatroomInfo`

参数 
```
{ "chatroomUserListPairList":   
[
    {
      "left": "10007138616@chatroom",
      "right": [
        "jingyan1188",
        "wxid_ig1xocwtlef622",
        "wxid_l4oazfwefo5d22",
        "wxid_wmh7tam1yqtn21",
        "wxid_u090p6ml0vqz22",
        "wxid_ug4v9gmgpkvc21",
        "wxid_dwne7k2o1rbj21",
        "wxid_1drx19czj6t421",
        "wxid_pnqawaskyjyd22",
        "wxid_05bukasy8pkj22",
        "wxid_q9lyrwohxtnb22",
        "wxid_n97lyx2vyyn412",<----
        "wxid_ewls28xy3uie22",
        "tianmeitaozi",
        "wxid_gh0exio0s99122",
        "wxid_okfysbnhpjse22",
        "wxid_l8oi8ch0bz6p22"
      ]
    }
  ]
]
}
```
#### Dubbo调用

方法 `SunApiResponse queryUsernameChatroomInfo(List<Pair<String, List<String>>> chatroomUserListPairList)`

参数
```
{ "chatroomUserListPairList":   
[
    {
      "left": "10007138616@chatroom",
      "right": [
        "jingyan1188",
        "wxid_ig1xocwtlef622",
        "wxid_l4oazfwefo5d22",
        "wxid_wmh7tam1yqtn21",
        "wxid_u090p6ml0vqz22",
        "wxid_ug4v9gmgpkvc21",
        "wxid_dwne7k2o1rbj21",
        "wxid_1drx19czj6t421",
        "wxid_pnqawaskyjyd22",
        "wxid_05bukasy8pkj22",
        "wxid_q9lyrwohxtnb22",
        "wxid_n97lyx2vyyn412",<----
        "wxid_ewls28xy3uie22",
        "tianmeitaozi",
        "wxid_gh0exio0s99122",
        "wxid_okfysbnhpjse22",
        "wxid_l8oi8ch0bz6p22"
      ]
    }
  ]
]
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
      "10007138616@chatroom":
      {
        "wxid_1drx19czj6t421":
        {
          "chatroomName": "10007138616@chatroom",
          "username": "wxid_1drx19czj6t421",
          "nicknameInChatroom": "蓉"
        }
      }
    }
  }
```
* 异常

## 35.申请x-robot
```
用途：申请n个X机器人     @param n 申请数目
                      @return List<SunDevice>  申请成功后的n个X机器人列表
```
#### Http调用 

地址 `applyXRobot`

参数 
```
{    
    "n": 3
}
```
#### Dubbo调用

方法 `SunApiResponse applyXRobot(Integer n);`

参数
```
{    
    "n": 3
}
```
返回值 

* 正常
* 异常

## 37.解雇机器人
```
用途：将目标群里的目标机器人解雇，设配分配状态改为STATUS_UNMANAGE，可能会分配一个新的slave
```
#### Http调用 

地址 `fire`

参数 
```
{   "chatroomName": "10007138616@chatroom"
    "logicId":1904
}
```
#### Dubbo调用

方法 `SunApiResponse fire(String chatroom, Integer logicId)`

参数
```
{   "chatroomName": "10007138616@chatroom"
    "logicId":1904
}
```
返回值 

* 正常
* 异常

## 39. 启动群
```
用途：自动建一个 , 在群池中选则一个负载低的群
```
地址 `launchChatroom`
参数
#### Dubbo调用
方法 `SunApiResponse launchChatroom(LaunchChatroomStuff stuff);`
参数
stuff 启动群需要的物料
|名称      |类型    |说明    |
|:-------:|:-----:|:-----:|
|founders |List<String>|创始人 一般指需要拉进来的客户|
|name|String|群名|
|unit|Integer|是否需要判断好友关系Http调用 |
|useFansCluster|Boolean|是否选择使用拉粉集群|
|needProwl  |Boolean|是否需要拉入潜行号(钩子)| 
|useFansCluster|Boolean|是否需要判断好友关系Http调用|

返回值 
* 正常
* 异常

## 40.查询机器人ip列表
```
用途：查询机所有机器人除去ip为空的ip列表
```
#### Http调用 

地址 `queryRobotIpList`

#### Dubbo调用

方法 `SunApiResponse queryRobotIpList()`
返回值 

* 正常
* 异常

## 43.批量查询可达性 (可达, 即有x机器人为好友)
```
用途：查询usernameList目标用户中和x机器人是好友关系的用户
       @param usernameList 目标用户
       @return Set<String> 可达的usernames
```
#### Http调用
参数 
```
{    
    "usernameList":["wxid_d8flu0tbej6w22","wxid_ptto0m1biwj012"]
}
```
地址 `queryRobotIpList`

#### Dubbo调用

方法 `SunApiResponse contactable(List<String> usernameList)`
参数 
```
{    
    "usernameList":["wxid_d8flu0tbej6w22","wxid_ptto0m1biwj012"]
}
```
返回值 

* 正常
* 异常

## 44.清理X机器人好友列表
```
用途：清除x机器人的好友列表，usernameList是要需要删除的用户名列表，即要删除的x机器人列表
```
#### Http调用 

地址 `cleanUpXRobotFriend`

参数 
```
{    
    "usernameList":["wxid_d8flu0tbej6w22","wxid_ptto0m1biwj012"]
}
```
#### Dubbo调用

方法 `SunApiResponse cleanUpXRobotFriend(Collection<String> usernameList)`

参数
```
{    
   "usernameList":["wxid_d8flu0tbej6w22","wxid_ptto0m1biwj012"]
}
```
返回值 

* 正常
* 异常

## 45.根据群名片段模糊匹配群
```
用途：根据群名片段模糊匹配群，分页显示出来
     找到分页信息pageDto不为空的，否则就new一个分页信息，目的找到有效的分页信息 
```
#### Http调用 

地址 `cleanUpXRobotFriend`

参数 
```
{   
 "nameLike":"六年级"
 "PageDto":1
}
```
#### Dubbo调用

方法 `SunApiResponseWithPage getChatroomByNameLike(String nameLike, PageDto pageDto)`
|名称      |必填    |类型    |说明    |
|:-------:|:------:|:-----:|:-----:|
|nameLike |是      |String |群名    |
|pageDto  |否      |PageDto|分页信息|

pageDto的参数说明：如果pageDto为空，默认设置两项，当前页页码为1，pageSize为20
|名称      |必填    |类型    |说明    |
|:-------:|:------:|:-----:|:-----:|
|count    |否      |Integer |满足条件的数据量|
|curPageCount  |否      |Integer|当前页返回的数据量|
|pageNum    |否     |Integer |当前页页码, 页码从 1 开始|
|pageSize  |否      |Integer|每页条数|
参数
```
{   
 "nameLike":"六年级"
 "PageDto":1
}
```
返回值 

* 正常
```
return list of {@link com.baijia.storm.sun.api.common.model.SunWeChatroom
```
* 异常
```
1.pageDto要有效，即pageNum大于0，pageSize大于0，否则"分页信息有误"
```

## 46.获取好友信息列表
```
用途：获取好友信息列表 
```
#### Http调用 

地址 `searchFriendInfo`

参数 
```
{  null,
  "宇",
  {
    "count": 0,
    "curPageCount": 0,
    "pageNum": 7,
    "pageSize": 10
  }
}
```
#### Dubbo调用

方法 `SunApiResponseWithPage searchFriendInfo(String aliasOrUsername, String nickname, PageDto pageDto)`
|名称      |必填    |类型    |说明    |
|:-------:|:------:|:-----:|:-----:|
|aliasOrUsername    |是      |String |微信号或微信id|
|nickname  |是      |String|微信昵称【仅昵称时前缀匹配，aliasOrUsername不为空则模糊匹配】| 
|pageDto    |否     |PageDto|分页信息|

参数
```
{    
  null,
  "宇",
  {
    "count": 0,
    "curPageCount": 0,
    "pageNum": 7,
    "pageSize": 10
  }

```
返回值 

* 正常
```
 {
    "code": 0,
    "msg": "success",
    "data": [
      {
        "isBlockUser": 0,
        "username": "wxid_dbimkba71ub522",
        "alias": "wxhuangyufei",
        "nickname": "宇宙菲",
        "picUrl": "http://file.gsxservice.com/stormEarth/robotFiles/avatar/wxid_dbimkba71ub522.jpg",
        "city": "佳木斯",
        "province": "黑龙江"
      },
      {
        "isBlockUser": 0,
        "username": "wxid_dxffuzwgxxs422",
        "alias": "",
        "nickname": "宇轩妈妈",
        "picUrl": "http://file.gsxservice.com/stormEarth/robotFiles/avatar/wxid_dxffuzwgxxs422.jpg",
        "city": "",
        "province": ""
      }
}
```
* 异常
```
1.pageDto要有效，即pageNum大于0，pageSize大于0，否则"分页信息有误"
```

## 49.强制更新群二维码信息
```
用途：机器人获取二维码的过程很慢，因此需要限制批量
```
#### Http调用 

地址 `updateChatroomQrcode`

参数 
```
{    
    "chatroomList":[7622198199@chatroom, 7852196099@chatroom]
}
```
#### Dubbo调用

方法 `SunApiResponse updateChatroomQrcode(List<String> chatroomList)`

参数
```
{   
    "chatroomList":[7622198199@chatroom, 7852196099@chatroom] 
}
```
返回值 

* 正常
* 异常


## 55.邀请人入群
```
用途：目标机器人邀请目标用户，进入指定群。判断群字段和邀请的用户列表是否为空，查群中成员列表。将邀请人列表中已经在群中的用户移除，只邀请不在本群中的人。
```
#### Http调用 

地址 `getChatroomManagedByRobot`

参数 
```
{    
  "logicId":7741,
  "chatroom":"5034632418@chatroom",
  "usernameList":[
    "wxid_wj6idebbpz2f22"
  ]
}
```
#### Dubbo调用

方法 `SunApiResponse chatroomInvite(Integer logicId, String chatroom, List<String> usernameList)`

参数
```
{    
  "logicId":7741,
  "chatroom":"5034632418@chatroom",
  "usernameList":[
    "wxid_wj6idebbpz2f22"
  ]
}
```
返回值 

* 正常
* 异常

## 56.同意好友申请
```
用途：目标机器人目标用户username存在添加好友请求且未过期则下发同意加好友任务，否则返回错误
```
#### Http调用 

地址 `acceptFriendRequest`

参数 
```
{    
  "logicId":7741,
  "username":"wxid_qk5nl9a0qpe722"
}
```
#### Dubbo调用

方法 `SunApiResponse acceptFriendRequest(Integer logicId, String username)`

参数
```
{    
  "logicId":7741,
  "username":"wxid_qk5nl9a0qpe722"
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"}]
```
* 异常
```
若没有logicId的机器人，result[{"code":-1,"msg":"No such logic id."}]
若是已经是机器人的好友，result[{"code":-1,"msg":"Already have friend relation."}]
若最新请求时间超过五天请求则无效，result[{"code":-1,"msg":"No valid friend request from username [" + username + "] to logic [" + logicId + "]."}]
```

## 57.根据username获取机器人基本信息
```
用途：根据username获取机器人基本信息，返回机器人信息或空
```
#### Http调用 
地址 `robotSurvey`
参数 
```
{    
    "username":"wxid_qk5nl9a0qpe722"
}
```
#### Dubbo调用

方法 `SunApiResponse robotSurvey(String username)`

参数
```
{    
    "username":"wxid_qk5nl9a0qpe722"
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"，data：“”}]
```
* 异常
```
若useername为空，result[{"code":-1,"msg":"Parm Error."}]
若没有此机器人，result[{"code":-1,"msg":"No related robot."}]
```

## 58.目标群开启邀请验证
```
用途：让目标群开启邀请验证
```
#### Http调用 
地址 `chatroomOpenVerifyInvitation`
参数 
```
{ 
      "chatroom":6807682072@chatroom" 
}
```
#### Dubbo调用

方法 `SunApiResponse chatroomOpenVerifyInvitation(String chatroom)`

参数
```
{ 
      "chatroom":6807682072@chatroom" 
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"}]
```
* 异常
```
若chatroom为空，result[{"code":-1,"msg":"Empty chatroomname."}]
```

## 59.目标群关闭邀请验证
```
用途：让目标群关闭邀请验证
```
#### Http调用 
地址 `chatroomCloseVerifyInvitation`
参数 
```
{     
    "chatroom":6807682072@chatroom" 
}
```
#### Dubbo调用

方法 `SunApiResponse chatroomCloseVerifyInvitation(String chatroom)`

参数
```
{     
    "chatroom":6807682072@chatroom" 
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"，data：“”}]
```
* 异常
```
若chatroom为空，result[{"code":-1,"msg":"Empty chatroomname."}]
```

## 60.为好友打标签
```
用途：为好友打标签，根据logicId查 好友列表和usernameList的交集，然后打标签。
```
#### Http调用 
地址 `addContactLabel`
参数 
```
{    
     "usernameList":"wxid_b461wje4zur822",
     "chatroom":"12097987087@chatroom"
     "labelName":"小学同学"
}
```
#### Dubbo调用

方法 `SunApiResponse addContactLabel(Integer logicId, List<String> usernameList, String labelName)`

参数
```
{    
     "usernameList":"wxid_b461wje4zur822",
     "chatroom":"12097987087@chatroom"
     "labelName":"小学同学"
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"}]
```
* 异常
```
若没有logicId的机器人，result[{"code":-1,"msg":"No valid device."}]
若是usernameList为空，result[{"code":-1,"msg":"Empty username list."}]
若标签为空，result[{"code":-1,"msg":"Empty labelName."}]
```
## 61.删除好友标签
```
用途：删除好友标签，根据logicId查 好友列表和usernameList的交集，然后删除标签。
```
#### Http调用 
地址 `addContactLabel`
参数 

```
{    
     "usernameList":"wxid_b461wje4zur822",
     "chatroom":"12097987087@chatroom"
     "labelName":"小学同学"
}
```
#### Dubbo调用

方法 `SunApiResponse addContactLabel(Integer logicId, List<String> usernameList, String labelName)`

参数
```
{    
     "usernameList":"wxid_b461wje4zur822",
     "chatroom":"12097987087@chatroom"
     "labelName":"小学同学"
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"}]
```
* 异常
```
若没有logicId的机器人，result[{"code":-1,"msg":"No valid device."}]
若是usernameList为空，result[{"code":-1,"msg":"Empty username list."}]
若标签为空，result[{"code":-1,"msg":"Empty labelName."}]
```
## 62.更新设备特化类型的配置
```
用途：根据机器人的类型去更新设备配置，根据指定specialized和新增DeviceConf参数，创建新的配置信息，后将所有指定类型的机器人全部更新配置。
```
#### Http调用 
地址 `updateDeviceSpecializedConf`
参数 
```
{   
}
```
#### Dubbo调用

方法 `SunApiResponse updateDeviceSpecializedConf(Byte specialized, DeviceConf deviceConf);`

参数
```
{    
}
```
返回值 

* 正常
```
 result[{"code":0,"msg":"success"}]
```
* 异常
```
specialized不在定义的机器人类型zhong
```

## 63.更新设备的配置
```
用途：更新全部机器人设备的配置，更改配置信息，后将所有的机器人全部更新配置。
```
#### Http调用 
地址 `updateDeviceConf`
参数 
```
{    
}
```
#### Dubbo调用

方法 `SunApiResponse updateDeviceConf(Integer logicId, DeviceConf deviceConf)`

参数
```
{    
}
```
返回值 

* 正常
* 异常
 ```
 logicId为空，"Invalid logicId."
 ```

## 64.新增设备的配置
```
用途：：新增机器人设备的配置，插入配置信息表，同步所有的机器人此配置。
```
#### Http调用 
地址 `insertDeviceConf`
参数 
```
{    
}
```
#### Dubbo调用

方法 `SunApiResponse insertDeviceConf(Integer logicId, DeviceConf deviceConf)`

参数
```
{    
}
```
返回值 

* 正常
* 异常
 ```
 logicId为空，"Invalid logicId."
 ```

## 65.查询机器人好友数量
```
用途：根据指定的机器人列表logicIdList，查询每个机器人拥有的好友数量。
```
#### Http调用 
地址 `queryRobotFriendCount`
参数 
```
{    
"logicIdList":[
    3964,
    4468,
    4471
  ]
}
```
#### Dubbo调用

方法 `SunApiResponse queryRobotFriendCount(List<Integer> logicIdList)`

参数
```
{  
result[
  {
    "code": 0,
    "msg": "success",
    "data": {
      "4468": 12,
      "4471": 8,
      "3964": 747
    }
  }
]
}
```
返回值 

* 正常
* 异常

## 66.查询群的Master机器人
```
用途：根据群名查出此群的Master机器人
```
#### Http调用 
地址 `queryChatroomMaster`
参数 
```
{   
    "chatroom":"5165341136@chatroom" 
}
```
#### Dubbo调用

方法 `SunApiResponse queryChatroomMaster(String chatroom)`

参数
```
{ 
   "chatroom":"5165341136@chatroom"  
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data": {
      "logicId": 2340,
      "username": "wxid_ou71fu4uay9k22",
      "qrCode": "http://file.gsxservice.com/stormEarth/robotFiles/qrCode/wxid_ou71fu4uay9k22.jpg"
    }
  }
]
```
* 异常
```
如果此群没有Master机器人，若标签为空，result[{"code":-1,"msg":"No robot has relation with this chatroom."}]
```

## 67.添加黑名单
```
用途：将usernameList里并不是机器人用户加入到黑名单中。（根据unit查可用的机器人，获得机器人对应的簇，将簇和要拉黑名单插入黑名单表中。）
```
#### Http调用 
地址 `addBlockUser`
参数 
```
{   
    "unit":2,
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用

方法 `SunApiResponse addBlockUser(Integer unit, List<String> usernameList)`

参数
```
{  
    "unit":2,
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
返回值 

* 正常
* 异常
```
usernameList为空，Empty username list.
根据unit查可用的机器人，若没有则No exclusive robots, can not add block list.
```


## 68.添加全局黑名单-永久
```
说明：现将usernameList中移除白名单所含的`AmAdminPo`，再移除机器人，所剩的usernames加入全局黑名单。（簇为-1）
```
#### Http调用 
地址 `addGlobalBlockUserForever`
参数 
```
{    
     "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用
方法 `SunApiResponse addGlobalBlockUserForever(List<String> usernameList)`

参数
```
{    
     "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
返回值 

* 正常
```
返回effectRowNum影响的行数
```
* 异常
```
usernameList 为空，"Empty username list."
```

## 69.添加全局黑名单-临时
```
用途：与上面的添加全局黑名单-永久除临时永久类型不一样，其它作用流程一样
```
#### Http调用 
地址 `addGlobalBlockUser`
参数 
```
{    
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用
方法 `SunApiResponse addGlobalBlockUser(List<String> usernameList)`

参数
```
{ 
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
返回值 

* 正常
```
返回effectRowNum影响的行数
```
* 异常
```
usernameList 为空，"Empty username list."
```

## 70.移除全局黑名单
```
用途：将usernameList移除黑名单。
```
#### Http调用 
地址 `removeGlobalBlockUser`
参数 
```
{    
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用
方法 `SunApiResponse removeGlobalBlockUser(List<String> usernameList)`

参数
```
{    
     "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
返回值 
* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":2
    }
  }

```
* 异常
```
usernameList 为空，"Empty username list."
```

## 71.添加全局昵称黑名单
```
用途：将非法的昵称列表添加到全局昵称黑名单中，不可以在使用。
```
#### Http调用 
地址 `addBlockNickname`
参数 
```
{
    "nicknameList":["黑昵称一",“黑昵称二"]
}
```
#### Dubbo调用
方法 `SunApiResponse addBlockNickname(List<String> nicknameList)`

参数
```
{
    "nicknameList":["黑昵称一",“黑昵称二"]
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":2
    }
  }
```
* 异常
```
nicknameList 为空，"Empty nickname list."
```

## 72.移除全局昵称黑名单
```
用途：将想要从黑名单的昵称中移除的nicknameList移除继续使用。
```
#### Http调用 
地址 `removeBlockNickname`
参数 
```
{
    "nicknameList":["昵称一",昵称二"]
}
```
#### Dubbo调用
方法 `SunApiResponse removeBlockNickname(List<String> nicknameList)`

参数
```
{
    "nicknameList":["昵称一",昵称二"]
}
```
返回值 

```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":2
    }
  }
```
* 异常
```
nicknameList 为空，"Empty nickname list."
```

## 73.添加全局消息内容正则黑名单
```
用途：添加全局消息内容到正则黑名单
```
#### Http调用 
地址 `addBlockMsgRegex`
参数 
```
{
     "content":"全局消息内容"
}
```
#### Dubbo调用
方法 `SunApiResponse addBlockMsgRegex(String content)`

参数
```
{     
     "content":"全局消息内容"
}
```
返回值 
*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
```
* 异常
```
content 为空，"Empty block msg regex."."
```

## 74.移除全局消息内容正则黑名单
```
用途：将此全局消息内容从正则黑名单移除
```
#### Http调用 
地址 `removeBlockMsgRegex`
参数 
```
{     
     "content":"全局消息内容"
}
```
#### Dubbo调用
方法 `SunApiResponse removeBlockMsgRegex(String content)`

参数
```
{     
     "content":"全局消息内容"
}
```
返回值 
*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
```
* 异常
```
content 为空，"Empty block msg regex."."
```

## 75.添加全局图片MD5黑名单
```
用途：
```
#### Http调用 
地址 `addBlockImgMD5`
参数 
```
{       
    "content":"图片的Url"
}
```
#### Dubbo调用
方法 `SunApiResponse addBlockImgMD5(String content)`

参数
```
{ 
    "content":"图片的Url"
}
```
返回值 

*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
```
* 异常
```
content 为空，"Empty block img md5."."
```
## 76.移除全局图片MD5黑名单
```
用途：将在黑名单中全局图片MD从黑名单中移除
```
#### Http调用 
地址 `removeBlockImgMD5`
参数 
```
{    
    "content":"图片的Url"
}
```
#### Dubbo调用
方法 `SunApiResponse removeBlockImgMD5(String content)`

参数
```
{ 
    "content":"图片的Url"
}
```
返回值 

*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
  
```
* 异常
```
content 为空，"Empty block img md5."
```

## 77.添加名片昵称黑名单
```
用途：添加名片昵称到黑明单
```
#### Http调用 
地址 `addBlockContactCardName`
参数 
```
{    
    "content":"名片昵称"
}
```
#### Dubbo调用
方法 `SunApiResponse addBlockContactCardName(String content)`

参数
```
{   
     "content":"名片昵称"
}
```
返回值 


*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
  
```
* 异常
```
content 为空，"Empty block contact card name regex."."
```

## 78.移除名片昵称黑名单
```
用途：将黑名单中指定的额名片昵称从黑名单中移除
```
#### Http调用 
地址 `removeBlockContactCardName`
参数 
```
{    
     "content":"名片昵称"
}
```  
#### Dubbo调用
方法 `SunApiResponse removeBlockContactCardName(String content)`

参数
```
{   
     "content":"名片昵称"
}
```
返回值 

*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":1
    }
  }
  
```
* 异常
```
content 为空，"Empty block contact card name regex."."
```

## 79.添加全局username白名单
```
用途：将指定的username加入全局白名单
```
#### Http调用 
地址 `addWhiteUsername`
参数 
```
{    
      "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用
方法 `SunApiResponse addWhiteUsername(List<String> usernameList)`

参数
```
{    
  "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```

返回值 

*正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":2
    }
  }
  
```
* 异常
```
usernameList 为空，"Empth usernameList is"
```


## 80.移除全局username白名单
```
用途：将白名单上username从白名单上移除
```
#### Http调用 
地址 `removeWhiteUsername`
参数 
```
{    
    "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
#### Dubbo调用
方法 `SunApiResponse removeWhiteUsername(List<String> usernameList)`

参数
```
{    
      "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"]
}
```
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "effectNum":2
    }
  }
  
```
* 异常
```
usernameList 为空，"Empth usernameList is"
```
 
## 81.换机器人到默认集群
```
用途：将群内拉粉的机器人换成同簇的masterslave。根据chatroom查到的masterLogicId不为空或不是拉分集群机器人，就返回"Can not replace to normal cluster."
查询群内slave不为空时，取消slave管理关系，并退群。
（1）群内的所有hs，hm不为空，则找到群内的同簇hm，解除原master的绑定，绑定chatroom和hm。转让群主给hm，原master退群。找到群内的同簇hs，绑定与chartroom。如果更换了master而没有更换slave，则执行一个调回调函数的任务。此任务目的是可以邀请别的机器人hs。
（2）群内的所有hshm为空的时候。取消master管理关系，查找所有在线机器人中的同簇的master，绑定群与master关系，如果原来的master是群主，则转让群主给新群主。原master退群。
最后可以修改master群主的昵称。
```
#### Http调用 
地址 `replace2NormalCluster`
参数 
```
{  
    "chatrooms":["6807682072@chatroom"]   
}
```
#### Dubbo调用
方法 `SunApiResponse replace2NormalCluster(String chatroom)`

参数
```
{    
    "chatrooms":["6807682072@chatroom"] 
}
```
返回值 

* 正常
* 异常
```
通过chatroom查询master的logicId为空或不是拉粉集群，"Can not replace to normal cluster.")　

```

## 82.机器人负载
```
用途：查询指定群的slave机器人的负载量
```
#### Http调用 
地址 `robotLoad`
参数 
```
{    
    "chatrooms":["6807682072@chatroom"] 
}
```
#### Dubbo调用
方法 `SunApiResponse robotLoad(List<String> chatrooms)`

参数
```
{    
     "chatrooms":["6807682072@chatroom"] 
}
```
返回值 

* 正常
* 异常

## 83.直播允许负载
```
用途：查询直播的允许负数（如果缓存中没查到那就用defaultLiveLoad的值6）
```
#### Http调用 
地址 `liveLoadLimit`
#### Dubbo调用
方法 `SunApiResponse liveLoadLimit()`
返回值 

* 正常
```
result[
  {
    "code": 0,
    "msg": "success",
    "data":
    {
     "result":4 
    }
  }
```

* 异常

## 84.群自我修复
```
用途: 指定群内机器人的master和slave个数保证在正常情况中，调用此接指定的所有群就恢复正常状态。
```
#### Http调用 
地址 `chatroomSelfRepair`
参数 
```
{   
    "chatroom":"11650029882@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse chatroomSelfRepair(String chatroom)`

参数
```
{ 
     "chatroom":"11650029882@chatroom"
}
```
返回值 
* 正常
```
result[
  {
    "code": 0,
    "msg": "success"
  }
]
```
* 异常
```
chatroomList为空,"Empty chatroom list."

```

## 85.多群自我修复
```
用途：指定多群内机器人的master和slave个数保证在正常情况中，调用此接指定的所有群就恢复正常状态。
```
#### Http调用 
地址 `chatroomSelfRepair`
参数 
```
{   
     "chatroom":["11650029882@chatroom","11650029332@chatroom"]
}
```
#### Dubbo调用
方法 `SunApiResponse chatroomSelfRepair(List<String> chatroom)`

参数
```
{   
     "chatroom":["11650029882@chatroom","11650029332@chatroom"]
}
```
返回值 

* 正常
* 异常

## 87.发送普通朋友圈
```
用途：指定logicId机器人发送内容为desc和图片的朋友圈。
```
#### Http调用 
地址 `timeLineNormal`
参数 
```
{ 
  "logicId":21096,
  "desc":"名师课程限时0元报名学习】\n<U+1F514>提分专家梦亚老师自创【初中数学高效解题法】，已帮助众多孩子实现了数学成绩的新突破。\n⚡不管孩子是80分，是100分，还是110分，跟着梦亚学数学，相信成绩都会有质的变化。\n【点下方地址，添加助教进群学习】\nhttps://w.url.cn/s/AxnaPcj",
 "imgUrls":
  [
    "http://img.gsxservice.com/86191004_0wwfitrn.jpeg",
    "http://img.gsxservice.com/86191007_sj2z2i7b.jpeg",
    "http://img.gsxservice.com/86191008_0fh2y5xi.jpeg",
    "http://img.gsxservice.com/86191010_h2sigtl6.jpeg",
    "http://img.gsxservice.com/86191011_jqq7dfoq.jpeg",
    "http://img.gsxservice.com/86191012_f5lp2z1o.jpeg",
    "http://img.gsxservice.com/86191014_df4oeozg.jpeg",
    "http://img.gsxservice.com/86191015_ye253lqc.jpeg",
    "http://img.gsxservice.com/86191018_dhq0y375.jpeg"
  ]
}
```
#### Dubbo调用
方法 `SunApiResponse timeLineNormal(Integer logicId, String desc, List<String> imgUrls)`

参数
```
{ 
  "logicId":21096,
  "desc":"名师课程限时0元报名学习】\n<U+1F514>提分专家梦亚老师自创【初中数学高效解题法】，已帮助众多孩子实现了数学成绩的新突破。\n⚡不管孩子是80分，是100分，还是110分，跟着梦亚学数学，相信成绩都会有质的变化。\n【点下方地址，添加助教进群学习】\nhttps://w.url.cn/s/AxnaPcj",
 "imgUrls":
  [
    "http://img.gsxservice.com/86191004_0wwfitrn.jpeg",
    "http://img.gsxservice.com/86191007_sj2z2i7b.jpeg",
    "http://img.gsxservice.com/86191008_0fh2y5xi.jpeg",
    "http://img.gsxservice.com/86191010_h2sigtl6.jpeg",
    "http://img.gsxservice.com/86191011_jqq7dfoq.jpeg",
    "http://img.gsxservice.com/86191012_f5lp2z1o.jpeg",
    "http://img.gsxservice.com/86191014_df4oeozg.jpeg",
    "http://img.gsxservice.com/86191015_ye253lqc.jpeg",
    "http://img.gsxservice.com/86191018_dhq0y375.jpeg"
  ]
}
```
返回值 

* 正常
* 异常
```
imgUrls中有重复的图片，"repeat imgUrl is!"
logicId查到的设备为空，"No such logic id."
logicId查到的设备不是在线机器人状态，"Invalid status logic id."
```

## 88.批量发送普通朋友圈
```
用途：批量指定logicId机器人发送内容为desc和图片的朋友圈。
```
#### Http调用 
地址 `timeLineNormal`
参数 
```
{    
 "logicId":21096,
  "desc":"名师课程限时0元报名学习】\n<U+1F514>提分专家梦亚老师自创【初中数学高效解题法】，已帮助众多孩子实现了数学成绩的新突破。\n⚡不管孩子是80分，是100分，还是110分，跟着梦亚学数学，相信成绩都会有质的变化。\n【点下方地址，添加助教进群学习】\nhttps://w.url.cn/s/AxnaPcj",
 "imgUrls":
  [
    "http://img.gsxservice.com/86191004_0wwfitrn.jpeg",
    "http://img.gsxservice.com/86191007_sj2z2i7b.jpeg",
    "http://img.gsxservice.com/86191008_0fh2y5xi.jpeg",
    "http://img.gsxservice.com/86191010_h2sigtl6.jpeg",
    "http://img.gsxservice.com/86191011_jqq7dfoq.jpeg",
    "http://img.gsxservice.com/86191012_f5lp2z1o.jpeg",
    "http://img.gsxservice.com/86191014_df4oeozg.jpeg",
    "http://img.gsxservice.com/86191015_ye253lqc.jpeg",
    "http://img.gsxservice.com/86191018_dhq0y375.jpeg"
  ],
  "packageId":303185822723399680
}
```

#### Dubbo调用
方法 `SunApiResponse timeLineNormal(Integer logicId, String desc, List<String> imgUrls, Long packageId)`

参数
```
{    
 "logicId":21096,
  "desc":"名师课程限时0元报名学习】\n<U+1F514>提分专家梦亚老师自创【初中数学高效解题法】，已帮助众多孩子实现了数学成绩的新突破。\n⚡不管孩子是80分，是100分，还是110分，跟着梦亚学数学，相信成绩都会有质的变化。\n【点下方地址，添加助教进群学习】\nhttps://w.url.cn/s/AxnaPcj",
 "imgUrls":
  [
    "http://img.gsxservice.com/86191004_0wwfitrn.jpeg",
    "http://img.gsxservice.com/86191007_sj2z2i7b.jpeg",
    "http://img.gsxservice.com/86191008_0fh2y5xi.jpeg",
    "http://img.gsxservice.com/86191010_h2sigtl6.jpeg",
    "http://img.gsxservice.com/86191011_jqq7dfoq.jpeg",
    "http://img.gsxservice.com/86191012_f5lp2z1o.jpeg",
    "http://img.gsxservice.com/86191014_df4oeozg.jpeg",
    "http://img.gsxservice.com/86191015_ye253lqc.jpeg",
    "http://img.gsxservice.com/86191018_dhq0y375.jpeg"
  ],
  "packageId":303185822723399680
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
imgUrls中有重复的图片，"repeat imgUrl is!"
logicId查到的设备为空，"No such logic id."
logicId查到的设备不是在线机器人状态，"Invalid status logic id."
```

## 89.发送卡片
```
用途：朋友圈发送卡片
```
#### Http调用 
地址 `timeLineCard`
#### Dubbo调用
方法 `SunApiResponse timeLineCard(Integer logicId, String desc, String imgUrl, String xml, Long packageId)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| logicId | 是 | String| 目标机器人|
| desc | 是 | String |要发送的朋友圈文案|
| imgUrl | 是 | String |要发的图片地址|
| xml|是|卡片内容||
返回值 

* 正常
* 异常

## 90.发送卡片
```
用途：发送
```
#### Http调用 
地址 `timeLineCard`
#### Dubbo调用
方法 `SunApiResponse timeLineCard(Integer logicId, String desc, String imgUrl, String xml)`

参数
参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| logicId | 是 | String| 目标机器人|
| desc | 是 | String |要发送的朋友圈文案|
| imgUrl | 是 | String |要发的图片地址|
| xml|是|String|卡片内容|
返回值 

* 正常
* 异常

## 91.查询好友，昵称模糊匹配
```
用途：指定目标机器人logicId，根据昵称nickname模糊匹配查出好友
```
#### Http调用 
地址 `queryRobotFriend`
参数 
```
{       "logicId":9024'
         "nickname":"宋老师"
}
```
#### Dubbo调用
方法 `SunApiResponse queryRobotFriend(Integer logicId, String nickname)`

参数
```
{      
         "logicId":9024'
         "nickname":"宋老师"
}
```
返回值 

* 正常
* 异常
```
logicId查到的设备为空，"No such logic id."
```

## 92.删除好友
```
用途：指定目标机器人logicId，删除微信号为username的好友
```
#### Http调用 
地址 `deleteFriend`
参数 
```
{    
     "logicId":9024,
      "username":"w868394348"
}
```
#### Dubbo调用
方法 `SunApiResponse deleteFriend(Integer logicId, String username)`

参数
```
{    
     "logicId":9024,
      "username":"w868394348"
}
```
返回值 

* 正常
* 异常
```
logicId查到的设备为空，"No such logic id."
logicId查到的设备不是在线机器人状态，"Invalid status logic id."机器人LogicId
```

## 93.判断是否为好友
```
用途：查询username是否为机器人LogicId的好友
```
#### Http调用 
地址 `isFriend`
参数 
```
{    
     "logicId":9024,
     "username":"wxid_ou71fu4uay9k22"
}
```
#### Dubbo调用
方法 `SunApiResponse isFriend(Integer logicId, String username)`

参数
```
{    
     "logicId":9024,
     "username":"wxid_ou71fu4uay9k22"
}
```
返回值 

* 正常
* 异常
```
logicId查到的设备为空，"No such logic id."
```

## 94.判断是否全部为好友
```
用途:判断username是否为机器人列表中所有机器人的好友

```
#### Http调用 
地址 `isFriendAll`
参数 
```
{    
   "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"],
   "username":"w72839824
}
```
#### Dubbo调用
方法 `SunApiResponse isFriendAll(List<String> usernameList, String username)`

参数
```
{    
   "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"],
   "username":"w72839824
}
```
返回值 

* 正常
* 异常
```
usernameList和username为空，"robotnameList or username is empty"
```

## 96.存在好友关系的机器人
```
用途：从usernameList中查处与username存在好友关系的机器人，返回存在好友关系机器人的微信号列表
```
#### Http调用 
地址 `getFriendUsernames`
参数 
```
{    
   "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"],
   "username":"wxid_2rbz9ebpikya22"
}
```
#### Dubbo调用
方法 `SunApiResponse getFriendUsernames(List<String> usernameList, String username)`

参数
```
{    
   "usernameList":[ "wxid_ou71fu4uay9k22", "wxid_ou71fu4uay9k72"],
   "username":"wxid_2rbz9ebpikya22"
}
```
返回值 

* 正常
* 异常


## 97.回收群
```
用途：回收群号chatroom的群，将群放入群池中。先将群内监视机器人移除掉，确保群主在群内并且是有效的master。踢出不是机器人的群内成员，群主邀请是同簇的x机器人入群。
```
#### Http调用 
地址 `putIntoPool`
参数 
```
{    
   "chatroom":"11650029882@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse putIntoPool(String chatroom)`

参数
```
{   
    "chatroom":"11650029882@chatroom" 
}
```
返回值 

* 正常
* 异常
```
没有群号为chatroom的群，"No such chatroom: " + chatroom + "."
没有管理该群的账号，"Can not put chatroom with account to pool."
```

## 98.账号相关的x机器人（小助手）
```
用途： 根据账户unit，查找与它相关的x机器人
```
#### Http调用 
地址 `relateXRobots`
参数 
```
{  
    "unit":3
}
```
#### Dubbo调用
方法 `SunApiResponse relateXRobots(Integer unit)`

参数
```
{   
    "unit":3
}
```
返回值 

* 正常
```
   返回List<Robot> xDevices x机器人列表
```
* 异常

## 99.封禁, 将该节点的状态置为封禁（下线）
```
用途：将logicId的机器人置为封禁。reason为封禁的原因，manual为是否手动设置。过程是将获取logicId的机器人设备的状态不是BANNED_STATUS改为STATUS_BANED，将STATUS_MANAGED改为STATUS_UNMANAGE。如果logicId的机器人的类型slave,会进行群修复。插入这两条修改状态的数据，然后将修改影响的行数作为机器人下线接口的参数返回。
```
#### Http调用 
地址 `bannedRobot`
参数 
```
{
    "logicId":9024,
    "manual":true
}
```
#### Dubbo调用
方法 `SunApiResponse bannedRobot(Integer logicId, boolean manual)`

参数
```
{    
    "logicId":9024,
    "manual":true
}
```
返回值 

* 正常
```
返回一个laidOffResult机器人下线接口的参数，修改影响的行数deviceRowsAffected，
allocationRowsAffected
```
* 异常
```
logicId找到的设备为空，"No robot with this logic id."
```

## 99.封禁, 将该机器人的状态置为封禁（下线)
```
说明：与上面接口作用一样，只是参数多了一个封禁原因的参数。
```
#### Http调用 
地址 `bannedRobot`
参数 
```
{
    "logicId":9024,
    "reason":"封禁此机器人的原因********",
    "manual":true
}
```
#### Dubbo调用
方法 `SunApiResponse bannedRobot(Integer logicId, String reason, boolean manual)`

参数
```
{ 
    "logicId":9024,
    "reason":"封禁此机器人的原因********",
    "manual":true   
}
```
返回值 

* 正常
```
返回一个laidOffResult机器人下线接口的参数，修改影响的行数deviceRowsAffected，
allocationRowsAffected
```
* 异常
```
logicId找到的设备为空，"No robot with this logic id."
```

## 100.封禁, 将该节点的状态置为封禁（下线)
```
用途：与上面接口作用一样，只是参数多了一个封禁操作人的参数。
```
#### Http调用 
地址 `bannedRobot`
参数 
```
{ 
    "logicId":9024,
    "reason":"封禁此机器人的原因********",
    "manual":true
    "operator":"操作人的名字"
}
```
#### Dubbo调用
方法 `SunApiResponse bannedRobot(Integer logicId, String reason, boolean manual, String operator)`

参数
```
{ 
    "logicId":9024,
    "reason":"封禁此机器人的原因********",
    "manual":true
    "operator":"操作人的名字"
}
```
返回值 

* 正常
```
返回一个laidOffResult机器人下线接口的参数，修改影响的行数deviceRowsAffected，
allocationRowsAffected
```
* 异常
```
logicId找到的设备为空，"No robot with this logic id."
```


## 102.报警内容
```
用途：在在所有能报警的群里发布报警内容。
```
#### Http调用 
地址 `alarmInRoom`
参数 
```
{    
    "content":"紧急公告*********"
}
```
#### Dubbo调用
方法 `SunApiResponse alarmInRoom(String content)`

参数
```
{    
     "content":"紧急公告*********"
}
```
返回值 

* 正常
* 异常



## 103.更新二维码
```
用途：指定更新机器人列表的二维码
```
#### Http调用 
地址 `updateSelfQrcode`
参数 
```
{    
     "logicId":[9024,9025]
}
```
#### Dubbo调用
方法 `SunApiResponse updateSelfQrcode(List<Integer> logicIdList)`

参数
```
{   
     "logicId":[9024,9025]
}
```
返回值 

* 正常
* 异常

## 104.更新二维码
```
用途：更新指定机器人的二维码
```
#### Http调用 
地址 `updateSelfQrcodeV2`
参数 
```
{    
    "logicId":9024
}
```
#### Dubbo调用
方法 `SunApiResponse updateSelfQrcodeV2(Integer logicId)`

参数
```
{   
  "logicId":9024
}
```
返回值 

* 正常
* 异常
```
logicId找到的设备为空，则"No such logic id."

```

## 106.添加群内管理员
```
用途：目标群中设置指定机器人作为管理员
```
#### Http调用 
地址 `addAdminInRoom`
参数 
```
{    
      "username": "wxid_ou71fu4uay9k22",
      "chatroom": "6807682072@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse addAdminInRoom(String username, String chatroom)`

参数
```
{    
      "username": "wxid_ou71fu4uay9k22",
      "chatroom": "6807682072@chatroom"
}
```
返回值 

* 正常
* 异常
```
chatroom或username字符为空，"Empty params."
chatroom查出null，"No existed chatroom"
username若是群主，则"Owner can not be admin."
username不在群内，"This username not in room."
username已经是管理员，"Already is admin."
如果群内人数小于群内管理限制40ADMIN_LIMI"Chatroom's memberCount is too small"
群主为空或者不能执行任务，"Owner is invalid."
群内的管理员个数若大于3，"Already has three admin."
```



## 107.移除群内管理员
```
用途：移除指定群内指定的管理员
```
#### Http调用 
地址 `removeAdminInRoom`
参数 
```
{    
      "username": "wxid_ou71fu4uay9k22",
      "chatroom": "6807682072@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse removeAdminInRoom(String username, String chatroom)`

参数
```
{    
      "username": "wxid_ou71fu4uay9k22",
      "chatroom": "6807682072@chatroom"
}
```
返回值 

* 正常
* 异常
```
chatroom或username字符为空，"Empty params."
chatroom查出null，"No existed chatroom"
username不是管理员，则"No admin with this username in room."
```

## 108.查询群内管理员列表
```
用途：根据群id查询群内管理员列表
```
#### Http调用 
地址 `queryAdminInRoom`
参数 
```
{  
    "chatroom":6807682072@chatroom"
}
```
#### Dubbo调用
方法 `SunApiResponse queryAdminInRoom(String chatroom)`

参数
```
{ 
     "chatroom":"6807682072@chatroom"
}
```
返回值 

* 正常
```
返回管理员列表
```
* 异常
```
chatroom为空，"Empty chatroom." 返回空列表
没有管理员，则"No existed chatroom"
```

## 109.查询群内管理员列表
```
用途：根据群ids查询各群内管理员列表，返回map<chatroom,List<AdminUsername>>
```
#### Http调用 
地址 `queryAdminInRooms`
参数 
```
{    
     "chatroom":[6807682072@chatroom，68076820672@chatroom]"
}
```
#### Dubbo调用
方法 `SunApiResponse queryAdminInRooms(List<String> chatrooms)`

参数
```
{    
     "chatroom":[6807682072@chatroom，68076820672@chatroom]"
}
```
返回值 

* 正常
* 异常
```
chatrooms为空，"Empty chatrooms."
```

## 110.查询群内slave管理员列表
```
用途：根据群ids查询各群内slave管理员列表，
          返回map<chatroom,List<slaveAdminUsername>>
```
#### Http调用 
地址 `querySlaveAdminInRooms`
参数 
```
{ 
     "chatroom":[6807682072@chatroom，68076820672@chatroom]"
}
```
#### Dubbo调用
方法 `SunApiResponse querySlaveAdminInRooms(List<String> chatrooms)`

参数
```
{   
    "chatroom":[6807682072@chatroom，68076820672@chatroom]"
}
```
返回值 

* 正常
* 异常
```
chatrooms为空，"Empty chatrooms."
```

## 111.修改昵称
```
用途： 修改指定机机器人的昵称
```
#### Http调用 
地址 `alterNickname`
参数 
```
{   
    "logicId":9024,
    "nickname":"教学助教小白"   
}
```
#### Dubbo调用
方法 `SunApiResponse alterNickname(Integer logicId, String nickname)`

参数
```
{   
    "logicId":9024,
    "nickname":"教学助教小白"    
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
conntent为空，则"param error"
logicId找到的设备为空，则"param error"
logicId找到的设备状态为不是线上机器人，则显示"Invalid status logic id."
```

## 112.修改头像
```
用途:更换指定机器人的头像
```
#### Http调用 
地址 `alterAvatar`
参数 
```
{
    "logicId":9024,
    "url":"http://file.gsxservice.com/stormEarth/robotFiles/qrCode/
11691131410_1542203764_21872.png"    
}
```
#### Dubbo调用
方法 `SunApiResponse alterAvatar(Integer logicId, String url)`

参数
```
{
    "logicId":9024,
    "url":"http://file.gsxservice.com/stormEarth/robotFiles/qrCode/
11691131410_1542203764_21872.png"    
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
conntent为空，则"param error"
logicId找到的设备为空，则"param error"
logicId找到的设备状态为不是线上机器人，则显示"Invalid status logic id."
```

## 113.修改签名
```
用途：指定要修改签名的设备号logicId，和修改后的签名content，去修改签名
```
#### Http调用 
地址 `alterSignature`
参数 
```
{    
    "logicId":9024,
    "content":"好好学习,天天向上"
}
```
#### Dubbo调用
方法 `SunApiResponse alterSignature(Integer logicId, String content)`

参数
```
{    
    "logicId":9024,
    "content":"好好学习,天天向上"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
conntent为空，则"param error"
logicId找到的设备为空，则"param error"
logicId找到的设备状态为不是线上机器人，则显示"Invalid status logic id."
```

## 114.好友验证
```
用途:某机器人微信账号被限制登陆，需要好友辅助验证。此接口为被限制的微信号提供三位机器人好友辅助验证的功能。
```
#### Http调用 
地址 `validationFriend`
参数 
```
{   
  "content":"验证码",
  "username":"wxid_ou71fu4uay9k22",
  "alias":"wxid_ou7u4uay9k22444",
  "clickId":9024
}
```
#### Dubbo调用
方法 `SunApiResponse validationFriend(String content, String username, String alias, String clickId)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| content | 是 | String|验证码|
| username | 是 | String |要验证的微信id|
| alias | 是 | String |要验证的微信号|
|clickId|是|Integer|要验证的设备id|
```
{   
  "content":"验证码",
  "username":"wxid_ou71fu4uay9k22",
  "alias":"wxid_ou7u4uay9k22444",
  "clickId":9024
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
1.content为空，result[{"code":-1,"msg":"parm Error"}]
```

## 115.两百人群发文本
```
用途:指定机器人发送群发好友文本信息，发送人数不能超过200。
```
#### Http调用 
地址 `broadcastText`
参数 
```
{
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"两百人群发Text测试"
}   
```
#### Dubbo调用
方法 `SunApiResponse broadcastText(Integer logicId, List<String> usernameList, String content)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| logicId | 是 | Integer|指定的机器人|
| usernameList | 是 | String |要群发的好友列表|
| content | 是 | String |要发送的文本内容|
```
{    
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"两百人群发Text测试"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
1.logicId为空，"param error"
2.content为空，"param error"
3.logicId查到的设备为空"No such logic id."
4.logicId查到的设备状态不能取任务 ,"Invalid status logic id."
5.usernameList群发的好友个数大于200,"Only 200 people are supported."
```

## 116.两百人群发图片
```
用途:指定机器群发好友图片，发送人数不能超过200。
```
#### Http调用 
地址 `broadcastImage`
参数 
```
{
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"图片地址"
}   
```
#### Dubbo调用
方法 `SunApiResponse broadcastImage(Integer logicId, List<String> usernameList, String content)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| logicId | 是 | Integer|指定的机器人|
| usernameList | 是 | String |要群发的好友列表|
| content | 是 | String |要发送的语音地址|
```
{    
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"图片地址"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
1.logicId为空，"param error"
2.content为空，"param error"
3.logicId查到的设备为空"No such logic id."
4.logicId查到的设备状态不能取任务 ,"Invalid status logic id."
5.usernameList群发的好友个数大于200,"Only 200 people are supported."
```

## 117.两百人群发语音
```
用途:指定机器人群发好友语音，发送人数不能超过200。
```
#### Http调用 
地址 `broadcastVoice`
参数 
```
{
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"语音地址"
}   
```
#### Dubbo调用
方法 `SunApiResponse broadcastVoice(Integer logicId, List<String> usernameList, String content)`

参数
| 名称           | 必填           | 类型  | 说明   |
| :-----------: |:-------------: |:-----:|:-----:|
| logicId | 是 | Integer|指定的机器人|
| usernameList | 是 | String |要群发的好友列表|
| content | 是 | String |要发送的语音地址|
```
{    
	"logicId":10019,
	"usernameList":["wxid_6nfiww7wutja22"],
	"content":"语音地址"
}
```
返回值 

* 正常
```
result[{"code":0,"msg":"success"}]
```
* 异常
```
1.logicId为空，"param error"
2.content为空，"param error"
3.logicId查到的设备为空"No such logic id."
4.logicId查到的设备状态不能取任务 ,"Invalid status logic id."
5.usernameList群发的好友个数大于200,"Only 200 people are supported."
```

