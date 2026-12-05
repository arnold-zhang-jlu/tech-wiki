## 问题现象

Codex 每次发送消息后出现 Reconnecting...。

多次重连后才能正常返回结果。

系统代理正常开启，其他应用可以正常访问网络。

## 解决方案

打开 Codex 全局配置文件：

```bash
open -e ~/.codex/config.toml
```

添加以下配置：

```[features]
respect_system_proxy = true
```

如果已经存在 [features] 区块，直接添加对应配置项，避免重复声明。

1. 保存配置文件。
2. 使用 Command + Q 完全退出 Codex。
3. 重新启动 Codex。
