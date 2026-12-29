<div align="center">

![Zepp Sport Robot 项目横幅](assets/readme-banner.svg)

# Zepp Sport Robot

**Zepp 运动数据 API 的历史研究与开源实现参考**

[源码](main.py)　·　[依赖](requirements.txt)　·　[Actions](https://github.com/hungryeleven/Zepp_Sport_Robot/actions)　·　[上游项目](https://github.com/FlameTech6/Zepp_Sport_Robot)

</div>

> [!WARNING]
> 这个项目涉及向运动平台写入步数数据，可能与实际运动记录不符，并影响第三方平台或违反服务条款。仅供获授权的技术研究与代码审阅；不要用于伪造运动记录、排名、奖励或其他用途。项目未重新实测，不能保证兼容性、数据同步或账号安全。

## 项目内容

| 组成 | 用途 |
| --- | --- |
| [main.py](main.py) | Python 实现的 Zepp 平台接口交互与数据处理研究代码 |
| [requirements.txt](requirements.txt) | Python 项目依赖声明 |
| [.github/workflows](.github/workflows/) | 现有 GitHub Actions 工作流配置，包含定时任务相关历史实现 |

## 已知限制

- 上游记录：部分账号的 Zepp 步数发生变化，但微信运动等第三方平台不更新；原因未确定，设备绑定只是未经确认的推测。
- 源项目说明运动记录写入可能不可逆。不要在真实账号上尝试未经授权的数据变更。
- 本仓库不是 Zepp 官方客户端与服务，尚无本次重新运行、安全审计或兼容性验证。源码开放并不等于没有安全风险。

## 阅读与研究

先静态审阅源码、依赖与工作流，关注 API 通信、响应处理和自动化边界。研究时可用本地模拟数据代替真实运动平台；不在代码、截图、Issue 或日志中暴露账号密码、令牌及个人信息。

## 来源与许可

- 原项目：[FlameTech6/Zepp_Sport_Robot](https://github.com/FlameTech6/Zepp_Sport_Robot)，感谢原作者及贡献者。
- 本仓库保留原有 [AGPL-3.0 许可](LICENSE)；具体第三方组件的许可按原声明。
- 旧版说明仍可从 [README 历史记录](https://github.com/hungryeleven/Zepp_Sport_Robot/commits/main/README.md) 查阅；本次仅整理入口说明，不修改代码、定时任务或账号配置。
