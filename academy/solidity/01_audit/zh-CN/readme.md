# 第一课：智能合约审计方法与技巧

Author：[Sm4rty](https://twitter.com/Sm4rty_)

Translation: [SunSec](https://twitter.com/1nf0s3cpt)

**摘要：**
本文概述了智能合约审计的方法和流程。虽然没有通用的方法，但这篇文章提供了让读者如何建立自己的审计流程。此外，本文还介绍了许多审计资源和建议，以帮助你成为一位高效的合约审计师。

让我们开始吧。

## **步骤1：阅读文档和开发心智模型**

在开始审计之前，首先必须先了解项目，包括技术设计、项目目标、合同类型等。有很多资料可以帮助审计师了解和掌握项目。

1. 白皮书或技术文件。
2. 程序注释和 Natspec
3. 项目网站/Blog等。

**建立心智模型 (分析流程)**

在阅读文档的同时，为审计建立一个心智模型是非常关键的。审计将建立在你对智能合约分析的心智模型基础上。在深入研究细节之前，我们必须对要审计的合约有一定的了解。

***一些工具可以帮助你协助完成这个过程：***

**[Solidity Metrics:](https://marketplace.visualstudio.com/items?itemName=tintinweb.solidity-metrics)**

该插件将为用[solidity](https://solidity.readthedocs.io/)编写的项目生成代码量测、复杂性、调用图和风险概况报告。它将帮助你初步了解智能合约的概况。

![https://user-images.githubusercontent.com/2865694/78451004-0252de00-7683-11ea-93d7-4c5dc436a14b.gif](https://user-images.githubusercontent.com/2865694/78451004-0252de00-7683-11ea-93d7-4c5dc436a14b.gif)

**[Solidity Visual Developer](https://marketplace.visualstudio.com/items?itemName=tintinweb.solidity-visual-auditor)**：这个插件主要是特别强调**以安全为中心的**语法和语义，例如：详细的 Class 概要、可视图，图表，进阶 Solidity 代码分析，以及对 Visual Studio Code 的优化。你可以用它来自动生成智能合约调用图和UML图。

![https://user-images.githubusercontent.com/2865694/57710279-e27e8a00-766c-11e9-9ca9-8cde50aa31fc.gif](https://user-images.githubusercontent.com/2865694/57710279-e27e8a00-766c-11e9-9ca9-8cde50aa31fc.gif)

## **步骤2：使用工具：**

**静态分析工具：** 

在这一步，我们将运行一些静态分析工具。静态分析工具是用来分析智能合约的常见安全漏洞和容易发生的错误问题。静态分析工具将大大减少你的漏报率，并帮助你侦测到人工分析不容易发现的问题。

我们可以使用[Mythx](https://mythx.io/), [Slither](https://github.com/crytic/slither), [Mythril,](https://github.com/ConsenSys/mythril) [4naly3er](https://github.com/Picodes/4naly3er), 以及其他很多工具来做扫描。

**模糊测试工具：** 

模糊测试涉及向智能合约提供大量随机输入并观察其反应。模糊测试的目的是找到边缘情况和意外行为，这可能发现安全漏洞或错误。 
我们可以使用[Echidna](https://github.com/crytic/echidna)、[Foundry Fuzz](https://book.getfoundry.sh/forge/fuzz-testing)或其他一些工具进行模糊处理。

需要注意的是，虽然这些工具可以提供有价值的发现并识别许多潜在的问题，但它们不能替代彻底的人工审查，这是我们的下一步。

---

## **第3步：人工代码分析**。

现在，我们知道了项目协议的概况，并对智能合约有了一个相应了解。让我们深入到智能合约中，开始人工分析。开始逐行阅读程序，以获得对智能合约的深入了解。

像一个攻击者一样思考，找出可能出错的地方。以下是我最常寻找的一些检查。

1. 常见的智能合约错误
2. 关键功能中的访问控制检查
3. 检查智能合约是否符合标准
4. 函数调用的流程
5. 检查所有用户控制的输入
6. 现实的攻击场景和边缘案例

很多实际影响程序的 bug 和漏洞都是针对协议的。找到这些特定于协议的 bug 需要对协议有透彻的理解和一些想像力。通过集思广益和寻找类似案例来确定协议的问题。

**程序注解：**

当审计一个复杂或庞大的函数库时，重要的是需要记录任何看起来有问题的东西。可以透过一些笔记软件，如 notepad, notion, 或 Evernote。

VScode插件[Inline Bookmarks](https://marketplace.visualstudio.com/items?itemName=tintinweb.vscode-inline-bookmarks)也可以帮助你完成这个过程。在阅读代码时，我们可以在发现bug或怀疑有漏洞的地方添加审计标签。我们可以稍后轻松透过快捷找到它。

![https://user-images.githubusercontent.com/2865694/69681775-67803c80-10af-11ea-8e99-c79caf7781a5.gif](https://user-images.githubusercontent.com/2865694/69681775-67803c80-10af-11ea-8e99-c79caf7781a5.gif)

## **第4步：编写 POC**。

POC 是对一个想法的可行性证明，在智能合约审计中，它的作用是验证该漏洞是否有效。现在我们发现了一些漏洞，我们可以使用foundry、hardhat或brownie等框架编写一些PoC测试。下面是我们整理出写PoC的几种方法。

1. **单元测试**
2. **在分叉上进行开发**。
3. **模拟**

在每个 PoC 中提供足够的注解说明是非常重要的，这既是为了我们自己快速回忆，也是为了让其他人了解在做什么。

## **步骤5：编写报告**。

一份好的报告应该包含。

1. **漏洞的摘要**：对漏洞的清晰和简明的描述。
2. **影响**：这一部分是审计人员提供协议可能遭受的损失或损害的详细情况。
3. **分配严重程度**：严重程度可根据影响、可能性和其他风险因素分为高、中、低或信息性。
4. **概念证明** ：一个有效的PoC可能是Hardhat/Foundry测试文件中可以触发漏洞的攻击脚本，或任何设法以某种方式利用项目的漏洞的代码。
5. **缓解步骤**：在这一节中，审计师应提供关于如何缓解漏洞的建议。这将对项目有利，使其更容易解决这个问题。
6. **参考资料[可选]**：任何与该漏洞有关的外部参考链接。

## 彩蛋，如何提升审计能力？

1. 阅读审计报告：特别是Code4rena和Sherlock的报告。深入了解他们的内容，以进一步加深你的知识。
2. 不仅要阅读和了解智能合约的漏洞：还要尝试使用Foundry/Hardhat重现该漏洞。 [DeFiVulnLabs](https://github.com/SunWeb3Sec/DeFiVulnLabs)可以作为使用Foundry重现该漏洞的有用资源。
3. 解决各种智能合约的CTF，以获得安全研究的宝贵知识： 解出CTFs题目比其他形式的学习更有效。CTF: [Ethernaut](https://ethernaut.openzeppelin.com/)、[Damn Vulnerable DeFi Application](https://www.damnvulnerabledefi.xyz/)、[CTF Protocol](https://www.ctfprotocol.com/)、[QuillCTF](https://quillctf.super.site/)、[Paradigm CTF](https://github.com/paradigmxyz/paradigm-ctf-2021)。
4. 阅读Immunefi的BugFix报告和最近的黑客分析：尝试在本地重现该漏洞。 [DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs)可以作为使用Foundry复制DeFi黑客事件的有用资源。
5. 学习时做笔记是一个需要培养的重要习惯：它可以帮助你更好地保留信息，使你更容易回忆起重要的概念。在学习任何东西时都要做自己的笔记。就我个人而言，我使用Notion来记录我的日常学习内容。
6. 通过参与社区活动保持信息畅通：一些顶级的Discord服务器可以密切注意其更新内容，如[Spearbit](https://discord.com/invite/spearbit23), [DeFiHackLabs](https://discord.gg/HtqdYn2ECa), [Secureum](https://discord.com/invite/vGebCTSfNx), [Immunefi](https://discord.com/invite/immunefi), [Blockchain Pentesting](https://discord.com/invite/5JZERC5Vxs) 等。
7. 理解金融和数学概念：一些漏洞往往需要对金融或复杂的数学计算有深刻的理解。掌握这些技能将使你在竞争中获得优势。
8. 最后，需要充分的睡眠时间：审计工作需要高度的注意力和精神敏锐度。如果没有充足的睡眠和营养，你将无法完成一份出色的审计报告。

### **学习资源**
****[Guardian - Solidity Lab](https://lab.guardianaudits.com/)****

[**Auditing Mindmap**](https://github.com/Quillhash/Smart-contract-Auditing-Methodology-mindmap)

****[Initiation to Audits](https://www.youtube.com/watch?v=3xUHvx7IkfM)****

[**How to become a Smart contract Auditor**](https://cmichel.io/how-to-become-a-smart-contract-auditor/)

[**Web3 Security Library**](https://github.com/immunefi-team/Web3-Security-Library)

**[Smart Contract Auditing Heuristics](https://github.com/OpenCoreCH/smart-contract-auditing-heuristics)**

[**DeFi Hack Labs**](https://github.com/SunWeb3Sec/DeFiHackLabs)

[**3 Ways to write PoC**](https://www.joranhonig.nl/3-ways-to-write-a-proof-of-concept/)
