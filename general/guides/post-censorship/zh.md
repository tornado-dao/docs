# Tornado Cash 制裁后教程

这是8月8日危机后使用龙卷风现金的指南。 当OFAC决定制裁组织和智能合约时。 这导致了广泛的审查制度。 结果，用户很脆弱，无法访问其资金。

## 社区应用

社区构建的源代码可以在官方社区 [git 上找到。](https://development.tornadocash.community/tornadocash/classic-ui) 有关如何查看更改的教程，请参阅 [Micah 的指南](https://notes.ethereum.org/@GW1ZUbNKR5iRjjKYx6_dJQ/Bk8zsJ9xj)。

* 当前构建版本：**ea97a39**
* 更改日志: [#003](https://development.tornadocash.community/tornadocash/classic-ui/pulls/10)

**如果使用受制裁的地址进行交易，请参阅 [RPC 配置说明](#RPC)**。

### ENS 内容

最新的社区版本应在以下位置提供：

* Classic: 
    * [tornadocash.3th.ws](https://tornadocash.3th.ws)（推荐）
    * [tornadocashcommunity.eth.link](https://tornadocashcommunity.eth.link) 
* Nova:
    * [nova.tornadocash.3th.ws](https://nova.tornadocash.3th.ws)（推荐）
    * [nova.tornadocashcommunity.eth.link](https://nova.tornadocashcommunity.eth.link) 

### TOR 网络

**如果您使用的是 TOR 浏览器，请启用浏览器历史记录，否则事件将不会被缓存。**

现在可以使用社区解析器 (3th.ws) 通过洋葱隐藏服务访问构建，如果没有响应，请查看 [网络状态页面](https://status.torproject.org/) 以了解可能的中断。

* [onion.tornadocash.3th.ws](https://onion.tornadocash.3th.ws)
    * [h76qqhctmyehsaoazm7fqtncitt3vrdixoshwhuu7vpgzh3mld7dt2qd.onion](https://h76qqhctmyehsaoazm7fqtncitt3vrdixoshwhuu7vpgzh3mld7dt2qd.onion/)
* [onion.nova.tornadocash.3th.ws](https://onion.nova.tornadocash.3th.ws)
    * [tytltckkqi3g6djjmiaorobu5jgshgwpdqelgmdcabnp2l7whj6sdhid.onion](https://tytltckkqi3g6djjmiaorobu5jgshgwpdqelgmdcabnp2l7whj6sdhid.onion)

### IPFS 详情

如果您无法访问这些链接，则需要从域详细信息中获取 IPFS 内容哈希和链接。 访问 ENS 应用程序域页面：

* Classic：[tornadocash.eth](https://app.ens.domains/name/tornadocash.eth/details)
* Nova：[nova.tornadocash.eth](https://app.ens.domains/name/nova.tornadocash.eth/details)


例如，Classic (tornadocash.eth) 的 IPFS 链接将如下所示：
```
ipfs://bafybeiguelxw5aanwnhvaea5vjhknmcdmwvujne36wgabnkmcbt3563toa
```

此链接的内容哈希是 `bafybeiguelxw5aanwnhvaea5vjhknmcdmwvujne36wgabnkmcbt3563toa`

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
        * https://bafybeiguelxw5aanwnhvaea5vjhknmcdmwvujne36wgabnkmcbt3563toa.ipfs.dweb.link
    * `ipfs.tornadocash.is` (社区网关) 
        * https://bafybeiguelxw5aanwnhvaea5vjhknmcdmwvujne36wgabnkmcbt3563toa.ipfs.tornadocash.is
    * `ipfs.cf-ipfs.com` 
        * https://bafybeiguelxw5aanwnhvaea5vjhknmcdmwvujne36wgabnkmcbt3563toa.ipfs.cf-ipfs.com
 
 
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