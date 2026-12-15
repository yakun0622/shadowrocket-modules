# Shadowrocket Modules

独立维护 Shadowrocket 模块，优先采用域名规则拦截广告，尽量避免误伤正常业务。

## 模块列表

| 模块 | 版本 | 说明 | 地址 |
| --- | --- | --- | --- |
| 小蚁摄像机去广告 | 1.0.0 | 23 条规则，无需 MITM 或脚本 | [Raw](https://raw.githubusercontent.com/yakun0622/shadowrocket-modules/main/modules/Xiaoyi-AdBlock.sgmodule) |

## 安装

1. 复制模块 Raw URL。
2. 打开 Shadowrocket，进入配置 → 模块，添加远程模块。
3. 启用模块，以配置规则模式连接，重新打开 App 测试。
4. 确认正常后可移除主配置中重复的广告规则。

## 注意事项

- 小蚁规则来自此前请求日志分析及用户反馈；模块封装尚未在客户端独立验证。
- 域名拦截对经过 Shadowrocket 的匹配流量全局生效，并非仅限小蚁 App。
- 如出现登录、视频或其他业务异常，可关闭模块排查。
- 提交反馈时请脱敏日志中的设备标识、凭据和 IP 地址。

## 目录

- `modules/`：独立模块，每个 App 单独维护。
