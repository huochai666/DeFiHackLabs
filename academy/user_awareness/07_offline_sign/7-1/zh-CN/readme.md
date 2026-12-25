# Lesson 7: 离线签名可能会掏空你的钱包 (Part 1/2)

作者: [ZenGo Wallet](https://zengo.com/)

翻译：Helen

ZenGo Wallet团队一直以来持续性地进行「区块链与Ｗeb3资讯安全」研究，本次我们将分享Ｗeb3 去中心化应用（简称：dapp)的「离线签名不同标准使用」的调查结果，并引领读者重新审视2022年度其中一件最大型的骇客事件：OpenSea 离线签名网站遭钓鱼攻击，导致价值数百万美元的NFT被盗。

在本文中，我们将重新审视及说明该事件「原始攻击手法」、评估OpenSea的「智能合约更新、缓解措施」并验证OpenSea仍然有机会受到同样的攻击。

最后我们将会提供实用的建议给读者。

### [](#key-takeaways)要点

*   离线签名无论何时它的危险性都存在，且常常导致资产损失。这情况也存在于有效的OpenSea智能合约中。
*   旧版OpenSea智能合约更容易有此诈骗状况。
*   即便是新版的SeaPort合约也不一定幸免于此攻击。
*   我们在研究过程中已经见识到多种此类诈骗手法。

_**本文章第二部分将会介绍SeaPort智能合约未知的潜在攻击向量**_

[](#opensea-original-incident-explained-wyvernv1)OpenSea 原始事件说明: WyvernV1
----------------------------------------------------------------------------------------------

根据[Cointelegraph](https://cointelegraph.com/news/opensea-monthly-volumes-top-5b-as-nfts-continue-to-mainstream)报导，在骇客事件发生前，OpenSea是交易量领先的 NFT交易平台，其2022年1月交易金额超过 $50亿美金。直到2022年2月钓鱼诈骗事件爆发。

### ***现在，为了更好地理解此骗局发生过程，我们先来了解OpenSea的正常上币流程：***

### [](#step-1)第一步

*   NFT卖家首先要「授权」OpenSea智能合约作为相关 「NFT 集合」的运营商。这意味著 OpenSea 智能合约将拥有与集合中的 NFT 进行「交互」和「移动」的必要权限，以便在交易完成后将 NFT 从卖方的钱包转移到买方的钱包。
    
*   此「授权」的功能是设计于「NFT 集合」合约中，引用EIP-721 & EIP-1155标准函数值`SetApprovalForAll`；这意味著每个 ERC721 和 ERC1155 合约（NFT）都应该在其合约代码中包含此函数。
    
*   此函数须设定两种参数:
    *   NFT 所有者批准管理的NFT之「地址」或「合约」。
    *   布林（原文：Boolean）值，指定 NFT 所有者是「授予」还是「撤销」对指定地址或合约的批准。（若其状态设定为`true`表「授予批准」）
  
    以下是用户在平台上setApprovalForAll操作画面：
    
   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217187568-146cb7f2-3df2-4c9e-af11-eb436bd12b90.png" alt="Cover" width="60%"/>
   </div>

### [](#step-2)第二步

NFT卖家完成第一步「授权」后，为了在OpenSea应用程序UI上架参数（ listing parameters ）（比如价格），卖家会被要求「签署」一份代表这些参数的「离线消息」（ offline message ）（此讯息会包含「卖家的以太坊私钥」，以验证卖家对 NFT 的所有权。）

一旦完成签署，OpenSea会更新NFT状态为「可购买状态」。

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217187985-a72b2b88-6700-418c-8c0a-018a79cdbc25.png" alt="Cover" width="60%"/>
   </div>

### [](#step-3)第三步

当买方完成购买，系统会将「购买」的列表参数及储存于资料库的列表签名回传给智能合约验证。当确认参与交易的各方的真实性，以及所交换数据的完整性后，合约将继续将NFT转移给买方，卖方则收到ETH（或其他任何代币）。

由于签名是销售参数和「卖家私钥」的衍生品，潜浮的骇客无法伪造有效签名透过操作系统合约窃取 NFT。

为了克服此困难，诈骗者会使用极低的价格或0元出售受害者珍贵的NFT，诱骗他们在列表讯息上签名。其利用大部分的使用者不知道讯息参数的机制，诈骗者会使用各种钓鱼手法，在OpenSea用户不知情的情况下，骗取OpenSea用户签署恶意列表讯息，以获得真正的私钥。

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217188687-4c25a904-b458-4576-a650-dd0dfd243846.png" alt="Cover" width="40%"/>
   </div>

这就是2月骗局发生的事情经过：诈骗者诱骗受害者在不知不觉中以 0 美元的价格上架他们珍贵的 NFT，从而设法积累了受害者的恶意上架签名。 这使得诈骗者可以在迁移到新合约之前立即「购买」所有这些 NFT（价格为 0）。

[这里](https://twitter.com/TalBeerySec/status/1495331621351968769)可以获得更多相关资讯．

[](#the-first-migration-wyvernv2)第一次迁移：WyvernV2
--------------------------------------------------------------

OpenSea早在2022年2月攻击发生前，便计划搬迁至 WyvernV2，此计划有机会作为EIP-712加快签名的缓解措施。EIP-712 允许用户更好地理解「讯息」，因为显示了参数，用户不再需要在难以理解的十六进制字符串上签名。

然而，尽管这些参数是可见的，但非专家用户仍然很难理解这些参数的含义。
   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217191194-43d27361-16a7-4b21-bd78-985d5c0c4013.png" alt="Cover" width="40%"/>
   </div>

[](#the-latest-migration--seaport)最新迁移 ：SeaPort
------------------------------------------------------------------

2022 年 6 月，OpenSea 从上述 WyvernV2 合约迁移到其当前最新的 SeaPort 合约。迁移的主要目的是改善交易体验并允许额外的功能，例如：集合报价、更高级的交换选项，以及通过使用更有效的实施机制来节省Gas。

[这里](https://twitter.com/atareh/status/1528126971846066176)、 [这里](https://twitter.com/opensea/status/1536756396158599168)可以找到有关 SeaPort 的更多信息 。

SeaPort和WyvernV2都支持 EIP-712 签名。 尽管 SeaPort 的签名更清晰，但它并没有让非专业用户更容易理解。 其使用复杂的结构来表示上市价格和收取费用。

[](#are-we-saved-no-heres-how-we-reproduced-the-attack-on-openseas-newest-smart-contract-seaport)我们得救了吗？ 否：以下是我们如何重现对 OpenSea 最新智能合约 (SeaPort) 的攻击
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

因SeaPort 复杂的签名结构，欺诈者可以轻松诱骗毫无戒心的用户通过钓鱼网站签署恶意列表。这也凸显了签名（和交易）资讯对用户更加透明的必要性。

使用 OpenSea 的最新版本，我们想确认攻击是否仍然可行。 在此之前，我们必须深入研究 OpenSea 当前的 SeaPort 智能合约。简言之，SeaPort 智能合约中上架和购买与上面描述的过程类似，但是签名结构完全改变了：
   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217193339-77b3ad8f-09b2-4af2-9dfe-72fc20cf0638.png" alt="Cover" width="80%"/>
   </div>

### ***让我们分 3 个步骤深入研究关键签名参数：***

### [](#step-1-1)第一步

上架价值由一个名为consideration的数组表示。 该数组的每个元素代表购买交易的另一个接收者。 如果选择常规上架（非拍卖模式），startAmount 和 endAmount 则默认为相等的数值，并以 wei 计算（如果上架币种设置为ETH，如示例中）

### [](#step-2-1)第二步

例如，如果我选择以 1 ETH 的价格列出我的 NFT

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217193691-890743e7-2d6d-4bbb-b57f-d41c66927a4e.png" alt="Cover" width="80%"/>
   </div>

系统会自动计算 wei 中的所有对价值，然后签名请求将显示：

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217193898-12261641-a31b-4bb9-81c1-93c5ae68066c.png" alt="Cover" width="40%"/>
   </div>

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217193954-997e99ab-0c70-4667-a61e-4d3109fff736.png" alt="Cover" width="40%"/>
   </div>

在这个例子中，第一个考虑单元格代表要转移到卖方地址（签名者）的价值，第二个单元格代表要转移到操作系统的价值（由操作系统前端自动生成），它代表 2.5% 的价值。

由于收集版税为 0%，因此只有 2 个单元格。

### [](#step-3-1)第三步

当购买 NFT 且恢复的参数与 DB 参数匹配时：

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217194213-b8f51f6f-53d6-4e49-8110-68ea0f54686c.png" alt="Cover" width="60%"/>
   </div>

订单将完成，SeaPort 合约会将 NFT（因为它被批准）从卖方的钱包转移到它的新所有者——买方。

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217194395-d06081b0-e910-433e-bc9b-1dfc0f70c1f9.png" alt="Cover" width="60%"/>
   </div>

这些是在合约中表示的订单参数：

   <div align=center>
   <img src="https://user-images.githubusercontent.com/107821372/217194563-7b488c46-9de5-44a7-8f12-d69f28972713.png" alt="Cover" width="60%"/>
   </div>

_**[这里](https://support.opensea.io/hc/en-us/articles/4449355421075-What-does-a-typed-signature-request-look-like-)可以找到更多关于参数的资讯**_

如您所见，「对价」是签名中确定上市价值的唯一输入。 如果诈骗者让卖家签署一份欺诈性清单（其中「对价」没有价值），他将能够免费拿走 NFT——假设 SeaPort 合同被批准为该集合的转移运营商。

一旦骗子有了签名，他就可以发送带有用户签名的交易（例如使用 ethers.js 库）。

   <div align=center>
   <a href="https://www.youtube.com/watch?v=PPdyUl5Qie4">
   <img src="https://user-images.githubusercontent.com/107821372/217198450-0873374f-1739-4c95-a4c3-da9a50e387d5.png" alt="Cover" width="80%"/>
   </a>
   </div>

[](#recommendations)给用户的安全建议
-----------------------------------

*   用户应该准确了解自己正在签署的内容——在本文案例中，了解“consideration”代表出售价格至关重要。但是，在大多数情况下，我们不能期望用户理解这种显示的签名结构。
    
*   用户在签署可用于合约的 EIP712 签名时需格外谨慎。
    
*   针对签名内容，钱包须为用户提供更加直观且易于理解的信息，并且在其他情况下警告用户防范恶意签名——就像 ZenGo 的 ClearSign 技术一样。
    

[](#want-to-learn-about-part-2)想了解第 2 部分？
----------------------------------------------------------

[这里](https://github.com/Yumistar/DeFiHackLabs-Draft2/tree/main/academy/user_awareness/07_offline_sign/7-2)





