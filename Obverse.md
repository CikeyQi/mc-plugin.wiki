# 正向 WebSocket 配置文档

### 准备开始

- 请确保 Minecraft 服务器有公网 IP

### 服务端配置文件

以下为服务端配置项详解，请根据提示正确配置。配置完成后需要重启服务器或使用命令`/queqiao reload`重载生效

- **enable**
  - 总开关。请配置为`true`
- **debug**
  - 调试模式。请配置为`false`
- **server_name**
  - 服务器名称，请尽量使用英文，不要有空格，当有多个服务器时，请使用不同的名称。_必填_
- **access_token**
  - 验证 Token，不要有空格。按需填写即可
- **message_prefix**
  - 在游戏中通过插件转发的群聊消息前面会显示该前缀，留空则不显示。按需填写即可
- **websocket_server**

  - **enable**
    - 正向 ws 开关。请配置为`true`
  - **host**
    - 正向 ws 服务开启地址。请配置为`127.0.0.1`
  - **port **
    - 正向 ws 服务开启端口。请填写一个未被程序占用的端口，并在策略组/防火墙放行该端口

- **websocket_client**
  - **enable**
    - 反向 ws 开关。请配置`false`
  - **reconnect_interval**
    - 反向 ws 重连间隔时间。正向 WebSocket 模式下保持默认即可
  - **reconnect_max_times**
    - 反向 ws 最大重连次数。正向 WebSocket 模式下保持默认即可
  - **url_list**
    - 反向 ws 地址。正向 WebSocket 模式下保持默认即可
- **subscribe_event**
  - **player_chat**
    - 聊天事件。按需配置即可
  - **player_death**
    - 死亡事件。按需配置即可
  - **player_join**
    - 登录事件。按需配置即可
  - **player_quit**
    - 退出事件。按需配置即可
  - **player_command**
    - 命令事件。按需配置即可

### Minecraft 配置文件

以下为 Minecraft 服务器目录下**server.properties**配置文件，仅列出需要用到的配置项

- **enable-rcon**
  - Rcon 服务开关。请配置为`true`
- **rcon.port**
  - Rcon 服务端口。请填写一个未被程序占用的端口，并在策略组/防火墙放行该端口
- **rcon.password**
  - Rcon 服务密钥。按需填写即可

### 插件配置文件

以下为机器人插件配置项详解，请根据提示正确配置。配置完成后需要重启机器人生效

- **WebSocket 服务**

  - 反向 ws 开关。请关闭

- **WebSocket 路由**

  - 反向 ws 路由。正向 WebSocket 模式下保持默认即可

- **WebSocket 端口**

  - 反向 ws 端口。正向 WebSocket 模式下保持默认即可

- **WebSocket 密钥**

  - 反向 ws 密钥。正向 WebSocket 模式下保持默认即可

- **发送群组名称**

  - 在游戏中通过插件转发的群聊消息前面会显示群组名称。按需配置即可

- **发送服务器名称**

  - 在 QQ 中通过插件转发的游戏消息前面会显示服务器名称。按需配置即可

- **修饰用户发言**

  - 通过插件转发的消息中，用户名字和消息之间的内容。按需填写即可

- **发送图片**

  - 需要客户端安装[ChatImage Mod](https://www.mcmod.cn/class/9111.html)才可使用，未安装请关闭，安装则打开

- **服务器群组配置列表**

  - **服务器名称**
    - 服务器名称。请与**服务端配置文件**中的`server_name`保持一致
  - **WebSocket 服务**
    - 正向 ws 开关。请打开
  - **WebSocket 地址**
    - 正向 ws 地址。请配置为`ws://IP:端口号`，这里的 IP 是 Minecraft 服务器的公网 IP，端口号请与**服务端配置文件**中的`websocket_server.port`映射出来的端口保持一致
  - **WebSocket 密钥**
    - 正向 ws 密钥。请与**服务端配置文件**中的`access_token`保持一致
  - **断连重试次数**

    - 正向 ws 重连最大尝试次数。按需填写即可

  - **是否启用 Rcon**
    - Rcon 服务开关。按需配置即可
  - **Rcon 地址**
    - Rcon 服务地址。请配置为 Minecraft 服务器的公网 IP
  - **Rcon 端口**
    - Rcon 服务端口。请与**Minecraft 配置文件中**的`rcon.port`映射出来的端口保持一致
  - **Rcon 密码**
    - Rcon 服务密码。请与**Minecraft 配置文件**中的`rcon.password`保持一致
  - **断连重试次数**
    - Rcon 服务重连最大尝试次数。按需填写即可
  - **开启同步群组列表**
    - 与当前服务器开启消息同步的群号。_必填_
  - **推送机器人列表**
    - 当前使用的推送消息机器人 QQ。_必填_
  - **指令前缀**
    - 当群内消息使用该前缀时则判定为使用命令。_必填_
  - **可用指令的用户**
    - 可以使用 Rcon 指令的用户 QQ，相当于 OP 权限。_必填_
  - **屏蔽词正则表达式**
    - 屏蔽消息内部分内容与特殊符号。按需填写即可

- **调试模式**
  - 调试模式。请关闭

### 注意事项

1. 请尽量使 Minecraft 服务器与机器人同时重载配置文件，避免超时未连接
2. 如果无法连接，请自行测试端口是否正常放行