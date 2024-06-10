# Tornado Cash 制裁后教程

这是8月8日危机后使用龙卷风现金的指南。 当OFAC决定制裁组织和智能合约时。 这导致了广泛的审查制度。 结果，用户很脆弱，无法访问其资金。

## 社区应用

社区构建的源代码可以在官方社区 [git 上找到。](https://git.tornado.ws/tornadocash/classic-ui) 有关如何查看更改的教程，请参阅 [Micah 的指南](https://notes.ethereum.org/@GW1ZUbNKR5iRjjKYx6_dJQ/Bk8zsJ9xj)。

* 当前构建版本：**023c463**
* 稳定构建版本: **023c463**
* [更改日志](https://git.tornado.ws/tornadocash/classic-ui/commits/branch/master)

**如果使用受制裁的地址进行交易，请参阅 [RPC 配置说明](#RPC)**。

最新的社区版本应在以下位置提供：

* Classic:
    * [tornado.ws](https://tornado.ws) 
    * [ipfs.io/ipns/tornadocash.eth](https://ipfs.io/ipns/tornadocash.eth/)
* Nova:
    * [nova.tornado.ws](https://nova.tornado.ws)
    * [ipfs.io/ipns/nova.tornadocash.eth](https://ipfs.io/ipns/nova.tornadocash.eth/)

### TOR 网络

**如果您使用的是 TOR 浏览器，请启用浏览器历史记录，否则事件将不会被缓存。**

如何通过 Tor 使用 Tornado 站点：[指南](../tor.md)。

### IPFS 详情

如果您无法访问这些链接，则需要从域详细信息中获取 IPFS 内容哈希和链接。 访问 ENS 应用程序域页面：

* Classic：[tornadocash.eth](https://app.ens.domains/name/tornadocash.eth/details)
* Nova：[nova.tornadocash.eth](https://app.ens.domains/name/nova.tornadocash.eth/details)


例如，Classic (tornadocash.eth) 的 IPFS 链接将如下所示：
```
ipfs://bafybeib4rg5gx7plrvzasrrqa3tcb3tnzm2goxhteaxsbem6hjpzsgihbu
```

此链接的内容哈希是 `bafybeib4rg5gx7plrvzasrrqa3tcb3tnzm2goxhteaxsbem6hjpzsgihbu`

### 本地 IPFS 部署（推荐）

* 勇敢的
     * 在浏览器中导航到 IPFS 链接
     * 出现提示时，选择 “使用 Brave 本地 IPFS 节点”

* 铬/火狐
     * 安装 IPFS 桌面
     * 安装 IPFS 伴侣扩展 ([Chrome](https://chrome.google.com/webstore/detail/ipfs-companion/nibjojkomfdiaoajekhjakgkdhaomnch?hl=zh) / [Firefox](https://addons.mozilla.org/zh/firefox/addon/ipfs-companion/))
     * 确保 IPFS 桌面已打开并有互联网连接
     * 在浏览器中导航到 IPFS 链接

### 验证和 IPFS 网关使用

* 获取内容哈希并为其添加前缀，后跟 `.` 到以下 IPFS 网关之一：
    * `ipfs.dweb.link` 
        * https://bafybeib4rg5gx7plrvzasrrqa3tcb3tnzm2goxhteaxsbem6hjpzsgihbu.ipfs.dweb.link
    * `ipfs.cf-ipfs.com` 
        * https://bafybeib4rg5gx7plrvzasrrqa3tcb3tnzm2goxhteaxsbem6hjpzsgihbu.ipfs.cf-ipfs.com
    * `ipfs.io`
        * https://ipfs.io/ipfs/bafybeib4rg5gx7plrvzasrrqa3tcb3tnzm2goxhteaxsbem6hjpzsgihbu

### 分散来源

Tornado Cash 的所有来源（代码）在 [提案 #30](https://tornado.ws/governance/30) 之后也是去中心化的，并且具有带有 IPFS contenthash 的 ENS 域。 完整指南可在 ENS 域 [sources.tornadocash.eth](https://app.ens.domains/sources.tornadocash.eth) 获取，实际 IPFS 哈希：`bafybeia2s5em2xypmtdifuyj62xwgveujygs4vzoqhbqd2um45wbdxxb6u`。 网关（直接链接）：https://ipfs.io/ipfs/bafybeia2s5em2xypmtdifuyj62xwgveujygs4vzoqhbqd2um45wbdxxb6u


## RPC

* 如果您想存款，您可能需要更改您的钱包 RPC，因为大多数提供商已阻止该协议。**Metamask、Infura 以及 Ankr 和 Alchemy 的默认提供者不禁止使用协议、治理和 TORN 进行交易**。

* 尝试在 [Chainlist](https://chainlist.org) 中搜索工作端点，这可能需要多次尝试（注意网络配置的 ChainID）。 下面显示了如何更改 MetaMask 的 RPC 提供程序的示例。

![](../../../.gitbook/assets/zOwfk4k.gif)

* 有时，访问该应用程序时，您可能会收到以下消息来解决此问题，请单击“打开设置”. 

![](../../../.gitbook/assets/xcNzhNG.png)


* 然后，您将看到一个下拉选择，默认为一个选择。 单击它并选择“自定义”选项。 

![](../../../.gitbook/assets/zrY5GEi.png)


* 根据您的网络在此处输入非审查 RPC 提供程序，这将解决应用程序问题。

![](/.gitbook/assets/dE13HsA.png)

* 然后，您可以自由地取款、存款、质押或参与去中心化治理，就像从未发生过一样。

## FAQ

> 为什么我总是收到 `Failed to fetch relayers`  的错误消息？

* 此错误要么与连接不良有关，要么与您的网络上没有可用的中继器有关。 通常可以通过刷新来解决。

> 为什么我总是收到 `Failed to fetch proving keys`  的错误消息？

* 此错误与连接不良有关，通常可以通过刷新或更改 VPN 位置以获得更好的延迟来解决。

> 为什么我在尝试提款时一直收到错误`Failed to fetch all deposit events from contract`？

* 此错误与连接不良或使用经过审查的 RPC 端点有关。 要解决此问题：
     * 更改 VPN 位置以获得更好的延迟
     * 尝试新的浏览器或访问方式
     * 将应用程序 RPC 配置配置为替代方案

> 为什么不能从我的钱包中存款？

* 自 OFAC 制裁以来，大多数 RPC 都会审查协议和治理的交易，您需要将钱包 RPC 配置为未经审查的端点。