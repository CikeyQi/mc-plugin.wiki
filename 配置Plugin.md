该配置文件在`mc-plugin\config\config\config.yaml`中

### WebSocket 路由地址

默认值：`"/yz/v3/mcqq"`

- WebSocket 服务器路由地址，如在MC端配置文件填写： `ws://127.0.0.1:9090/yz/v3/mcqq`

  ```yaml 
  mc_qq_ws_url: /yz/v3/mcqq
  ```

---

### WebSocket 端口

默认值：`9090`

- WebSocket 服务器端口，如在MC端配置文件填写： `ws://127.0.0.1:9090/yz/v3/mcqq`

  ```yaml 
  mc_qq_ws_port: 9090
  ```

---

### 是否发送群聊名称

默认值：`false`

- 是否在Bot发送到MC服务器的消息中加入群聊名称
    - `[群名称](群员)：你好`

  ```yaml 
  mc_qq_send_group_name: false
  ```

---

### Rcon 开关

默认值：`"false"`

- 关闭后单向将MC的消息推送至QQ

  ```yaml 
  rcon_enable: false
  ```

---


### Rcon 地址
**如果机器人与服务器不在同一电脑上，请填写Minecraft服务器的公网IP**

默认值：`"127.0.0.1"`

- MC 服务器 Rcon 地址

  ```yaml 
  rcon_host: 127.0.0.1
  ```

---

### Rcon 端口
**是你Minecraft端server.properties文件中rcon.port项填写的端口，不是你Minecraft服务器的端口号**

默认值：`25575`

- MC 服务器 Rcon 端口

  ```yaml 
  rcon_port: 25575
  ```

---

### Rcon 密码
**是你Minecraft端server.properties文件中rcon.password项填写的密码**

默认值：`"password"`

- MC 服务器 Rcon 密码

  ```yaml 
  mc_qq_rcon_password = "123456789"
  ```

---


### 推送群列表

默认值：`[]`

- 推送群列表

  ```yaml 
  group_list:
  - 10086
  ```
