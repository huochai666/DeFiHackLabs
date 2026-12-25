# DeFiHackLabs（简体中文入口）

这是 [SunWeb3Sec/DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs) 的简体中文入口。项目使用 Foundry 复现历史 DeFi 安全事件，并提供 Web3 网络安全课程。

> 免责声明：仓库内容仅用于教育、研究和防御目的，不能用于未经授权的攻击。请遵守适用法律、平台规则和负责任披露原则。

## 简体中文课程

- [Web3 网络安全学院（简体中文）](academy/zh-CN/)
- [链上交易调试课程](academy/zh-CN/#链上交易调试)
- [Solidity 智能合约安全与审计](academy/zh-CN/#solidity-智能合约安全与审计)
- [Move 安全开发](academy/zh-CN/#move-安全开发)
- [用户资产安全与反钓鱼、反诈骗](academy/zh-CN/#用户资产安全与反钓鱼反诈骗)

## 快速开始

1. 按照 [Foundry 官方文档](https://book.getfoundry.sh/getting-started/installation) 安装 Foundry。
2. 克隆仓库后初始化依赖：`git submodule update --init --recursive`。
3. 运行测试：`forge test`。具体课程和 PoC 目录中的 README 会说明所需命令。

## 关于翻译

上游目录结构、Solidity/Move 代码、测试名称、合约地址和交易哈希保持不变，方便与上游同步以及复现。简体中文译文位于各课程目录的 `zh-CN/readme.md`。如果发现术语、链接或格式问题，欢迎提交 Issue 或 Pull Request。

- [上游英文 README](README.md)
- [上游仓库](https://github.com/SunWeb3Sec/DeFiHackLabs)
