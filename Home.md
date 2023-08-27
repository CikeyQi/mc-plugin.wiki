- 基于 `Yunzai-Bot` 的与 `Minecraft Server` 互通消息插件

- 支持QQ群、QQ频道

- 项目地址：[CikeyQi/mc-plugin](https://github.com/CikeyQi/mc-plugin)

**Minecraft端与Yunzai端均需要公网IP，Yunzai端需要占用一个端口做ws服务端口，Minecraft端需要一个端口做rcon服务端口，必须满足条件才能互通**

## 功能

- 推送消息列表
    - 服务器 -> QQ
        - [x] 加入 / 离开 服务器消息
        - [x] 玩家聊天信息
        - [x] 玩家死亡信息（死亡信息为英文，非插件服务端不适用。）
    - QQ -> 服务器
        - [x] 指令
        - [x] 群员聊天文本
        - [x] 图片、视频等内容转换为 `[图片]`、`[视频]`

- 特殊消息支持
    - 群聊
        - [x] @ 消息
        - [x] 回复消息（转换成@消息）
    - 频道
        - [x] @ 消息
        - [x] 回复消息（转换成@消息）
    - 未支持的消息已被替换，如： `[图片]`、 `[视频]` 等等



## 致谢

- [@17TheWord](https://github.com/17TheWord) ：服务端文件授权。


## 许可证

本项目使用 [GNU AGPLv3](https://choosealicense.com/licenses/agpl-3.0/) 作为开源许可证。
