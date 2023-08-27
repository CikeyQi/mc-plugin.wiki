该配置文件在`\plugins\MC_QQ\config.yml`中

## 是否启用插件

  ```yaml 
  enable_mc_qq: true
  ```

---


## 请在冒号后填写 WebSocket 地址。
 - 若使用mc-plugin插件，请填写：`ws://127.0.0.1:9090/yz/v3/mcqq`

**如果机器人与服务器不在同一电脑上，请填写`ws://机器人IP:机器人端口/yz/v3/mcqq`**

  ```yaml 
  websocket_url: "ws://127.0.0.1:9090/yz/v3/mcqq"
  ```

---

## 发送到群消息中，玩家昵称与消息之间的符号

  ```yaml 
  say_way: "说："
  ```

---

## 是否启用 玩家死亡事件监听

  ```yaml 
  death_message: true
  ```

---

## 是否启用 加入/离开 服务器监听

  ```yaml 
  join_quit: true
  ```

---

## 服务器名称

  ```yaml 
  server_name: "Server"
  ```

---

## 是否启用 群名/频道名 前缀

  ```yaml 
  display_groupname: false
  ```

---

## 日志路径

  ```yaml 
  log_local: "./logs/"
  ```

---

## 日志名称

  ```yaml 
  log_name: "latest.log"
  ```

---