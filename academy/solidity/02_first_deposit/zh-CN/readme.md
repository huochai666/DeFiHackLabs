# Lesson 2: First Deposit Bug in CompoundV2 and its forks

作者: [Akshay Srivastav](https://twitter.com/akshaysrivastv)

翻译: [SunSec](https://twitter.com/1nf0s3cpt)

**注意**: 此问题 Compound 已修复，本文章仅教学使用，提升安全开发意识.

Compound Finance V2 是一个建立在以太坊区块链之上的去中心化借贷协议，该协议以去中心化和无信任的方式促进了加密货币资产的借贷，Compound 协议的简单性和稳健性已经吸引了数十亿美元作为其TVL，在高峰期超过 100 亿美元.

最近，CompoundV2 智能合约中发现了一个潜在的漏洞，允许攻击者窃取复合市场初始借贷人的资金.

让我们深入了解该漏洞的细节.

CToken 是一种有收益的资产 (可以想像成可以收利息的概念)，当用户将一些单位的加密资产存入 Compound 时就会被铸造出来。铸造给用户的 CToken 的数量是根据用户存入的加密货币的数量来计算的.

根据 CToken 合约的实作，存在两种 CToken 计算铸造多少数量的方法:

1. 首次存款 - 当 `CToken.totalSupply()` 为 `0`.
2. 所有后续存款


以下是CToken的实际代码，(为了更好地阅读，多余的代码和注释就拿掉了)，完成程序可参考 Compound [github](https://github.com/compound-finance/compound-protocol):

```
function exchangeRateStoredInternal() virtual internal view returns (uint) {
    uint _totalSupply = totalSupply;
    if (_totalSupply == 0) {
        return initialExchangeRateMantissa;
    } else {
        uint totalCash = getCashPrior();
        uint cashPlusBorrowsMinusReserves = totalCash + totalBorrows - totalReserves;
        uint exchangeRate = cashPlusBorrowsMinusReserves * expScale / _totalSupply;
        return exchangeRate;
    }
}

function mintFresh(address minter, uint mintAmount) internal {
    // ...
    Exp memory exchangeRate = Exp({mantissa: exchangeRateStoredInternal()});

    uint actualMintAmount = doTransferIn(minter, mintAmount);

    uint mintTokens = div_(actualMintAmount, exchangeRate);

    totalSupply = totalSupply + mintTokens;
    accountTokens[minter] = accountTokens[minter] + mintTokens;
    // ...
}
```

## 漏洞

从上述程序中存在一个关键的错误，可以被利用来窃取新部署的 CToken 市场的初始存款人的资金.

如果你仔细观察，这些公式可以被简化并写成以下内容.

```
Exchange rate = underlying.balanceOf(CToken) * 1e18 / CToken.totalSupply()

CToken amount = User deposit amount / Exchange rate
```
有发现到了吗?

如果交换汇率 (Exchange rate) 可以增加到大于用户的存款值，会发生什么？

CToken 的输出金额就会变成`0`.

### 详细分析:

由于交换汇率 (Exchange rate) 取决于 CToken 的总供应量与 CToken 合约的加密货币余额的比率，攻击者可以利用此问题来操纵交换汇率.
攻击流程:

1. 一旦 CToken 被部署并加入到借贷协议中，攻击者需要先 mint 最少量的 CTokens。 例如先存去 1 wei.

2. 然后攻击者向 CToken 合约存款转入加密货币，人为地抬高 `underlying.balanceOf(CToken)` 值.

    由于上述步骤，在下一次合法用户存款时，用户的 `mintTokens` 值将变得小于`1`，然后被 Solidity 四舍五入变成`0`。因为 EVM 不支持浮点数运算所以 `0.99` 会被 EVM 认为 `0`. 因此，用户在他的存款中获得了`0` CToken，而 CToken 的全部供应量则由攻击者持有.

3. 攻击者可以简单地将他的 cToken 余额兑换为 CToken 合约内全部的 `underlying 加密貨幣`.

同样的步骤可以再次进行，以窃取下一个用户的存款。

值得注意的是，这种攻击可以通过两种方式:
* 攻击者可以在 CToken 被添加到借贷协议后，简单地执行步骤1和2.
* 攻击者观察网络中的待处理交易，通过执行步骤1和2对用户的存款交易进行抢跑操作，然后用步骤3在用户交易完成后操作.


## 影响

一个复杂的攻击可以影响所有初始用户的存款，直到借贷协议所有者和用户被通知，协议暂停。由于这种攻击是一种可复制的攻击，它可以连续进行，以窃取所有试图存入新 CToken 合约的储户的存款.

损失金额将是用户向 CToken 所做的所有存款的总和，乘以相关代币的价格.

假设有 10 个用户，每个用户都试图将 `1,000,000` 个 USDT 存入 CToken 合约。 USDT 的价格为`1 美元`.
`總損失金額為 = $10,000,000 美元`

## 漏洞概念验证 (Proof of Concept)

作者写了一个 POC ，程序中也写上详细的解释，说明攻击的流程及影响，在 Github [repo](https://github.com/akshaysrivastav/first-deposit-bug-compv2) 

## 如何修复

防止此问题的解决方法是强制执行不能操作提款的最低存款限制。 这可以通过在第一次存款时将少量 CToken 代币铸造到 `0x00` 地址来完成。

```
function mintFresh(address minter, uint mintAmount) internal {
    // ...
    Exp memory exchangeRate = Exp({mantissa: exchangeRateStoredInternal()});

    uint actualMintAmount = doTransferIn(minter, mintAmount);

    uint mintTokens = div_(actualMintAmount, exchangeRate);

    /// THE FIX
    if (totalSupply == 0) {
        totalSupply = 1000;
        accountTokens[address(0)] = 1000;
        mintTokens -= 1000;
    }

    totalSupply = totalSupply + mintTokens;
    accountTokens[minter] = accountTokens[minter] + mintTokens;
    // ...
}
```
除了固定的`1000`值，还可以使用管理员者控制的参数值来控制每个 CToken 的销毁量。

另外，一个快速的解决方案是，协议所有者用少量的 `底層` 代币自己进行初始存款，然后将收到的 CToken 发送到 address(0)，从而永久地烧掉。

## Compound V2 Forks

由于 Compound 是用[Solidity](https://docs.soliditylang.org/en/v0.8.18/)开发的，这是一种在 EVM 上开发智能合约的语言。同一套合约可以部署到其他 EVM 兼容的链上。许多项目在BSC、Avalanche、Polygon等链上做了同样的事情，并吸引了数十亿美元的 TVL.

由于所有这些分叉项目都使用与 Compound 相同的智能合约，他们都容易受到本文提到的第一个存款错误的影响。他们应该尝试实施上述建议的修复措施，如果需要，可以联系我[@akshaysrivastv](https://twitter.com/akshaysrivastv) 以获得任何技术帮助.

该错误已报告给 Compound，问题也已修复，其多个分叉的项目也应该要立即修补此问题。这篇文章只为教育目的而写.

## 学习资源

https://github.com/code-423n4/2022-03-prepo-findings/issues/27

https://github.com/code-423n4/2022-12-caviar-findings/issues/442

[Spearbit Community Workshop: Zach Obront](https://www.youtube.com/watch?v=PPfhIiclupc)

[Protect against inflation attacks by using OpenZeppelin’s ERC4626Router](https://twitter.com/OpenZeppelin/status/1621185916256792576)
