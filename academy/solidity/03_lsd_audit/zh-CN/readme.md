# Lesson 3: 流动性质押审计指南

作者: [QuillAudits](https://twitter.com/QuillAudits)

翻译: [SunSec](https://twitter.com/1nf0s3cpt)

本文概述了流动性质押协议的概念以及用于评估这些协议的审计指南。这些指南涵盖了一系列易受攻击的地方，例如提款机制、取整误差、外部调用、手续费逻辑、loops、structs、锁定期限等等。

这篇文章将成为审计流动性质押协议的有用参考，有助于帮助您发现潜在的问题。

## 流动性质押是什么?

流动性质押是一种让使用者可以质押其加密货币并赚取回报，同时不会牺牲流动性的方法。使用者不需要将其货币质押并锁仓在固定时间内，而是可以获得一个代表其质押资产的流动代币。这个代币可以像任何其他加密货币一样进行交易或使用，使得使用者可以自由地使用其资产，同时仍然赚取货币质押的回报。
   
   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/220809684-2dafef16-a5b6-48d9-b37e-bdcbe9ae3a1c.png" alt="Cover" width="80%"/>
   </div>
   
例如，假设您有100 ETH想在以太坊网络上进行货币质押。您可以使用像Lido这样的流动性质押服务，将您的ETH进行质押，并以一种名为stETH的流动代币作为回报。使用stETH，您可以在赚取货币质押回报的同时，仍然可以交易或使用您的stETH。

## 让我们开始审计流动性质押合约

在开始分析合约代码之前，先看官方提供的技术文件，这可能是白皮书、README文件或其他文件。这些文件会介绍项目架构，合约代码，专有名词的概念。

### 在检查质押合约的规范文件时，请优先看以下几点：

* 收费类型及其计算方式
* 货币质押机制的回报方式
* 所有者的权限
* 合约是否持有ETH？
* 合约将持有哪些代币？
* 从哪个原始合约中分叉而来

检查规范与代码是否匹配。首先检查手续费和代币经济学，然后验证所有者的权限。检查所有的回报和手续费值是否符合文件要求。

## 哪些地方容易产生问题?

1. 奖励提取机制

   检查货币质押的奖励机制是否正确实现，以及奖励是否按比例公平地分配给所有参与者。
   项目可以通过两种方式分发奖励：自动定期或在用户请求时。提款函数可以根据协议的业务逻辑进行实现和定制。
   
   以下是一些检查点：

   * 检查是否有任何用户能够提取超过其奖励+质押金额的代币
   * 检查计算金额时是否存在溢出/下溢的情况
   * 检查在计算过程中是否存在某些参数可能对奖励产生负数
   * 如果此函数中使用了`block.timestamp`或`block.number`，请检查是否存在可能被利用的漏洞
   
2. 手续费计算：

   如果存款和提款需要支付一些手续费，请确认没有任何用户可以绕过此费用。此外，要警惕任何可能的溢出或下溢问题。只有管理员或合约所有者有权更改手续费。同时，请确认已经建立了最大手续费阈值，以防止管理员将其设置为过高的金额。
   
3. LP 代币铸币/销毁机制：

   验证代币铸造和销毁机制是否已正确实施，销毁功能应该要能撤销所有由铸造功能所做的状态更改，以确保代币的总供应量保持准确。
   此外，当资金池为空时，验证用户是否收到了适当数量的代币是至关重要的。
   
   铸造和销毁功能的逻辑应进行数学验证，以检核任何潜在漏洞。同时，代币的总供应量不应超过质押的资产。

4. 取整误差 (4舍5入)：

   虽然某些微小的舍入误差通常是无法避免和无需担忧的，但当可能会对其进行乘法运算时，这些误差可能会显著增加。极端的情况是，攻击者可以通过反复质押和赎回从舍入误差中获利。
   
   为了确定在较长时间内舍入误差是否会积累到大量资产，我们可以在数学上计算可能的舍入误差范围。

5. 质押期限：

   确保合约中的质押期限计算与指定的业务逻辑相符。验证用户不能通过绕过期限检查在质押期限结束之前赎回奖励。还要检查质押期限是否可以被攻击者利用以获取更多奖励。

6. 外部调用和代币处理：

   大多数外部调用将是对代币合约的调用。因此，我们必须确定质押合约将处理哪些类型的代币。必须检查外部调用是否存在任何错误和可重入攻击。如果未正确实现通缩型代币或具有转账费用的代币（如Safemoon），可能会出现问题。

7. 价格操纵检查：

   通过闪电贷进行价格操纵是DeFi项目最常见的黑客攻击之一。可能存在攻击者可以利用闪电贷在大量代币质押或赎回期间操纵价格的情况。仔细审查质押和赎回函数，以避免可能导致基于闪电贷的价格操纵攻击和其他用户资金损失的极端情况。

8. 其他检查：

   * Loops：如果合约逻辑涉及循环回圈，则必须确保没有超过块燃料限制。当 Array 大小非常大时，可能会发生 out of gas 错误，因此您应该检查可能增加 Array 大小的函数以及是否有任何用户可以利用它来引发DoS攻击.请查看此[报告](https://www.google.com/url?q=https://github.com/code-423n4/2022-06-putty-findings/issues/227&sa=D&source=docs&ust=1677128054454294&usg=AOvVaw3gM91sQvOggH5Uok1ldQHK)。
   
   * Structs：Staking 合约使用结构体类型来存储用户或流动池的数据。在函数中声明或访问结构体时，重要的是要指定使用“memory”或“storage”。这可能有助于节省一些Gas，但会造成计算不准确。有关更多信息，请参阅[本文](https://medium.com/coinmonks/ethereum-solidity-memory-vs-storage-which-to-use-in-local-functions-72b593c3703a)。
   
   * 抢跑交易 (Front-Running)：攻击者可能利用的抢跑交易。
   
   * 函数可见性/访问控制检查：任何声明为外部或公共的函数都可以被任何人访问。因此，重要的是确保没有公共函数可以执行任何敏感操作。必须验证stake协议已实施适当的控制以防止未经授权访问被质押的代币和系统基础架构。
   
   * 集中化风险：重要的是不要给予所有者过多的权力。如果管理员地址被骇，这可能会对协议造成重大损失。请验证所有者或管理员特权是否适当，并确保协议有应对管理员私钥泄露的计划。
   
   * ETH / WETH处理：合约通常包含用于处理ETH的特定逻辑。例如，当`msg.value> 0`时，合约可以将ETH转换为WETH，同时仍然允许直接接收WETH。当用户指定WETH作为代币但使用发送ETH时，这可能会破坏某些不变数并导致不正确的行为。
   
  到目前为止，我们已经讨论了流动性代币质押协议以及此类协定的审计指南。
  
  简言之，代币质押协议允许使用者在不牺牲流动性的情况下赚取额外奖励。我们已经概述了审计人员必须注意的质押合约中的常见问题，例如提款机制、手续费逻辑、LP 代币铸造/销毁机制、舍入错误、质押期限、外部调用和价格操纵检查。
  
  我们建议审计人员检查项目官方技术件，将规格与代码进行比对，检查费用和代币经济模型验证。除此之外，我们还建议进行一些额外的检查，例如对 Array 进行回圈，Struct 指定为 memory或 storage，以及抢跑交易等场景。这些指南将对审计流动性质押协议有所帮助，并有助于发现潜在的问题。

## 延伸阅读:

[DeFi Risk 101- An insecure fork of Masterchef](https://www.google.com/url?q=https://inspexco.medium.com/defi-risks-101-1-an-insecure-fork-of-masterchef-b44ca01b4e5e&sa=D&source=docs&ust=1677132410175689&usg=AOvVaw180xhoJbIov48c7otX-LlK)

[Polygon Yield Farm Exploit](https://www.google.com/url?q=https://cryptobriefing.com/polygon-yield-farm-crashes-zero-after-exploit/&sa=D&source=docs&ust=1677132417868263&usg=AOvVaw3h-b8eV6YHprUvDCb5DGor)

[SCSVS V2- Liquid Staking](https://www.google.com/url?q=https://github.com/ComposableSecurity/SCSVS/blob/master/2.0/0x200-Components/0x207-C7-Liquid-staking.md&sa=D&source=docs&ust=1677132424183933&usg=AOvVaw1KnZ5FOjTnpl1ay_CkeOQq)

[Security Risks of Staking Providers](https://www.google.com/url?q=https://runtimeverification.com/blog/security-risks-for-staking-providers/&sa=D&source=docs&ust=1677132434840543&usg=AOvVaw0ZUTVBM3VcTiX60hPvCxBM)

[Liquid Staking](https://www.google.com/url?q=https://www.finoa.io/blog/guide-liquid-staking/&sa=D&source=docs&ust=1677132447838820&usg=AOvVaw2RvZflu_I4ZGsWCIF3FTyW)

[Smart contract Auditing Heuristics](https://www.google.com/url?q=https://github.com/OpenCoreCH/smart-contract-auditing-heuristics&sa=D&source=docs&ust=1677132459011494&usg=AOvVaw2PFAeuRVmqqltA3XLrHDYJ)

## 审计报告样本:

[Euler Staking](https://github.com/Quillhash/QuillAudit_Reports/blob/master/Euler%20Staking%20Smart%20Contract%20Audit%20Report%20-%20QuillAudits.pdf)

[BollyStake](https://www.google.com/url?q=https://github.com/Quillhash/QuillAudit_Reports/blob/master/BollyStake%2520Smart%2520Contract%2520Audit%2520Report(new)%2520-%2520QuillAudits.pdf&sa=D&source=docs&ust=1677132477727119&usg=AOvVaw1NkvRag04h1SouBSPxsK4u)

[Stakehouse](https://code4rena.com/reports/2022-11-stakehouse/)

[PolyNuts Masterchef](https://github.com/Quillhash/QuillAudit_Reports/blob/master/PolyNuts%20Smart%20Contract%20Audit%20Report%20-%20QuillAudits.pdf)

[Pancakeswap Masterchef](https://certik-public-assets.s3.amazonaws.com/REP-PancakeSwap-16_10_2020.pdf)
