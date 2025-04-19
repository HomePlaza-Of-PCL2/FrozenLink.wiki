# 快速上手

## 开始之前

### 环境需求
+ git  
对于后续部署、开发有重大帮助。[Windows 下载地址](https://github.com/git-for-windows/git/releases/download/v2.49.0.windows.1/Git-2.49.0-64-bit.exe)
（Linux / MacOS 用户自己捣鼓去吧）
+ python >= 3.7.2  
推荐使用 Python 3.11.9 避免兼容性问题。[下载地址](https://www.python.org/downloads/release/python-3119)
+ requests ~= 2.32.3
+ urllib3 ~= 2.9.3

> [!IMPORTANT]  
> urllib3 版本一定不能是 3.x ！！！ 


## 开始部署

### 下载与依赖的安装
1. 下载 app.py 文件并 cd 到文件所在目录  
推荐直接使用 git clone 命令：`git clone https://github.com/HomePlaza-Of-PCL2/FrozenLink.git`  
再执行`cd FrozenLink`切换到目录。
2. 运行`python -m pip install requests`安装依赖

### 第一次运行、配置文件的修改与调试

1. 运行`python app.py`生成默认配置文件
2. 打开 config.json 按要求更改以下配置 （***注意：下方未提起的配置项请不要随意修改***）  
（获取 apikey 的方法请见 [MCS Manager 文档](https://docs.mcsmanager.com/zh_cn/apis/get_apikey.html)）
      ```
    {
        "ip": "<面板的 IP 地址（包含协议）>",
        "apikey": "<面板的 apiKey（参加上方说明）>",
        "debug": <调试模式开关（选填 true/false）>,
        "serverConfig": {
            "serverName": "<服务器名称>",
            "serverIP": "<服务器 IP 地址>",
            "serverPORT": "<服务器端口>"
        },
        "bulletinConfig": {        // 公告相关设置
            "bulletinEnabled": <公告开关（选填 true/false）>,
            "bulletinTitle": "这是公告标题",
            "bulletinContents": [
                "第一句话（这里支持分段，不分段也会自动换行的）",
                "第二句话（段落顺次排列下去）"
            ]
        }
    }
      ```  
3. 运行  
`python app.py`


### 注意事项  
- 停止服务请按下 Ctrl + C 触发 `KeyboardInterrupt` 退出。
- 该项目的mc服务器状态API使用的是 ***https://api.mcsrvstat.us/*** 如果出现主页响应缓慢可能是 api 的问题。
- 快捷加入服务器启动的是当前选择的版本 ***（PCL2 无法通配指定版本，但是服务器信息卡片上会显示版本帮助你下载）***  
- 这个 repo 与原 iceLink 不同，***并没有管理端与客户端的区别*** ，因为 FrozenLink 的设计初衷是让 ***服务器的管理员*** 可以实时监测服务器状态，而不是普通玩家。
