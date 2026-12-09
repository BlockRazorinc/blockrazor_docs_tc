---
description: 介紹BlockRazor BSC全節點同步的服務、優勢、目標用戶、Benchmark、價格、端點以及集成方法
metaLinks:
  canonical: full-node-synchronization.md
  alternates:
    - >-
      https://app.gitbook.com/s/jbyfG8gOgcdsK3wVxNdQ/streams/node-stream/bsc/full-node-synchronization
---

# BSC 全節點同步服務接入指南

<details>

<summary><strong>全節點同步是什麼</strong></summary>

全節點同步是 BlockRazor 在 Node Stream 下提供的低延遲節點同步服務，用於幫助用戶自己的 BSC 全節點更快同步到最新區塊和 world state。

</details>

<details>

<summary><strong>為什麼選擇全節點同步</strong></summary>

對於很多高頻交易系統和基礎設施系統來說，“本地節點能不能足夠快地同步到最新狀態”是一個共性問題，即使應用本身邏輯再快，後續策略判斷、數據分析和交易執行計算也仍然會受到滯後狀態的影響。

全節點同步的優勢，不只是“幫助節點連上網絡”，而在於它為依賴本地節點狀態的系統提供了更適合生產環境的低延遲同步方式。與單純訂閱區塊流不同，全節點同步並不是向用戶持續推送一份結構化數據，而是讓用戶自己的全節點直接與 BlockRazor 的高性能網絡節點建立 P2P 連接，利用BlockRazor的全球高性能網絡更快從高質量節點接收最新區塊和狀態更新。

</details>

<details>

<summary><strong>全節點同步適合哪些用戶</strong></summary>

* **Quant Team / Trading Bot / Searcher**\
  **依賴本地節點狀態做策略判斷、交易準備或鏈上分析的量化和交易系統。**
* **Infra / Node Teams**\
  **負責節點部署、狀態同步和底層鏈路優化的工程團隊。**

如果你的目標只是低延遲獲取確認後的區塊數據，Block Stream 通常就已經足夠。\
如果你的系統需要自己的本地節點盡快同步到最新區塊和 world state，那麼全節點同步會更合適。

</details>

### Benchmark

在本次統計期間，接入 BlockRazor Relay 的節點在法蘭克福、東京、都柏林和弗吉尼亞四個地區的區塊接收對比中，首到率達到 **93.11%–97.71%**，平均領先時間為 **11.02–15.39 毫秒**。

**統計時間：** UTC 時間 12 月 8 日 14:06 至 12 月 9 日 02:06，共 12 小時。

本次基準測試對比了各地區接入 BlockRazor Relay 的節點與未接入 Relay 的節點接收區塊的時間。通過比對節點接收同一區塊的日誌，統計哪一方先收到區塊，以及雙方的接收時間差。

| 地區   | 檢查時 peer 數 | Relay 首到率  | 未接入 Relay 節點首到率 | 平均領先     | 中位領先     |   P95 領先 |
| ---- | ---------- | ---------- | --------------- | -------- | -------- | -------: |
| 法蘭克福 | 299        | **97.33%** | 2.67%           | 11.75 毫秒 | 7.79 毫秒  | 31.63 毫秒 |
| 東京   | 299        | **97.71%** | 2.29%           | 15.39 毫秒 | 8.53 毫秒  | 50.94 毫秒 |
| 都柏林  | 300        | **93.11%** | 6.89%           | 12.71 毫秒 | 10.59 毫秒 | 30.65 毫秒 |
| 弗吉尼亞 | 300        | **97.04%** | 2.96%           | 11.02 毫秒 | 7.73 毫秒  | 28.67 毫秒 |

peer 數表示檢查時的對等節點數量，不代表區塊樣本數。P95 表示所統計領先時間的第 95 百分位數。

在四個地區的絕大多數對比樣本中，接入 Relay 的節點均先收到區塊。其中，東京的首到率最高，達到 **97.71%**；其次是法蘭克福的 **97.33%**、弗吉尼亞的 **97.04%** 和都柏林的 **93.11%**。

東京的平均領先時間和 P95 領先時間也最高，分別為 **15.39 毫秒**和 **50.94 毫秒**。都柏林的中位領先時間最高，為 **10.59 毫秒**。四個地區的中位領先時間為 **7.73–10.59 毫秒**，P95 領先時間為 **28.67–50.94 毫秒**。

本次測試結果表明，在該統計期間，接入 BlockRazor Relay 的節點在四個測試地區均具有區塊接收優勢，能夠更早獲取新收到的區塊數據。

### 價格

<table><thead><tr><th width="173.8984375">支付方式</th><th width="295.85546875">價格</th><th width="254.1796875">操作</th></tr></thead><tbody><tr><td>Personalized</td><td>$80 / enode / 日<br>$800 / enode / 月</td><td><a href="https://blockrazor.io/#/login?redirect=pricing&#x26;purchaseMode=personalized&#x26;chain=bsc&#x26;serviceId=bsc_enode&#x26;billing=day" class="button primary small">訂閱</a></td></tr><tr><td>Package</td><td>$1250 / month<br>和其他核心服務組合訂閱，享有更高價值。</td><td><a href="https://blockrazor.io/#/portal/pricing?redirect=pricing&#x26;purchaseMode=package&#x26;billing=month" class="button primary small">訂閱</a></td></tr></tbody></table>

### Relay IP

<table><thead><tr><th width="154">地區</th><th>Relay IP</th></tr></thead><tbody><tr><td>法蘭克福</td><td>64.130.47.75</td></tr><tr><td>東京</td><td>63.254.162.18</td></tr><tr><td>都柏林</td><td>141.98.217.82</td></tr><tr><td>弗吉尼亞</td><td>208.91.105.204</td></tr></tbody></table>

### 使用說明

#### 步驟1：採購Node Stream

1. 前往[https://www.blockrazor.io/](https://www.blockrazor.io/)，點擊右上角的【註冊】，完成註冊
2. 登錄控制台，前往【訂閱】- Node Stream，完成採購
3.  前往【服務】 - 【Streams】-【Node Stream】，點擊【編輯】

    <figure><img src="../../../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>
4.  輸入需要連接relay的Ethereum客戶端Enode，選擇離Ethereum客戶端最近的地區，點擊【確認】，完成添加

    <figure><img src="../../../.gitbook/assets/image (81).png" alt="" width="375"><figcaption></figcaption></figure>
5. 回到Enode列表，點擊【複製Relay Enode】

#### 步驟2：向relay開放端口

{% hint style="info" %}
如果你的Ethereum客戶端部署於AWS等雲服務，需在雲環境中額外配置安全組（security group）的入端(inbound)規則。
{% endhint %}

1. 進入自己的Ethereum客戶端所在服务器，設置防火牆允許Relay訪問

```
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="63.254.162.18" port port="30311" protocol="tcp" accept'
```

* source address是Relay的IP地址，可以在 [Relay IP](full-node-synchronization.md#relay-ip) 中查詢
* port是Ethereum客戶端允許Relay訪問的端口，一般默認為30311，用戶可根據自己節點配置修改

2. 重載防火牆配置，以使配置生效

```
sudo firewall-cmd --reload
```

#### 步骤3：设置Relay为TrustedNode（以Geth節點為例）

為確保Geth節點和Relay可以保持持續連接，建議在Geth節點的config.toml中添加Relay Enode

1. 在 config.toml文件中，找到 Node.P2P中的TrustedNodes字段，添加在步驟2中獲取的Relay Enode

```scheme
[Node.P2P]
TrustedNodes = ["enode://b5b4e5aa8d8f4568af755af6da0d4642b6475d8d87c3470632bdecab8f54e4e2936ec8ae0d6f34cff8b052235e81a281912c17dfcdbf40d6d3c281b78ada4134"]
```

2. 重啓Geth節點，指定config.toml啓動，`--config config.toml`

#### 步驟4：查詢連接狀態（以在Geth節點中開啓admin namespace為例）

1. 等待10分鐘，進入Geth節點， 執行命令，查看連接狀態

```
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"admin_peers","params":[],"id":1}' http://localhost:8545
```

2. 在返回的数据中查詢相應地區的Relay Enode地址（可前往控制台複製獲取），如查詢到地址存在則證明連接成功

```json
[
    {
        "enode": "enode://9ddacbcca0dc1d1b112d470552acc795fce5c3e9f50983fcd5cee7b47289914295acaef3163bea819bcc967461978425def13595deb7de4063295c40e593f320@52.205.173.134:53754",
        "id": "8be29a75ac2cf81e3aa37ccc119630a9dfc43c88d7b5200398a466f5ef9097c4",
        "name": "Geth/v1.4.5/linux-amd64/go1.21.7",
        "caps": [
            "eth/68"
        ],
        "network": {
            "localAddress": "127.0.0.1:30311",
            "remoteAddress": "52.205.173.134:53754",
            "inbound": true,
            "trusted": false,
            "static": false
        },
        "protocols": {
            "eth": {
                "version": 68
            }
        }
    }
]
```

{% hint style="info" %}
如經查詢發現連接狀態異常，有可能是因為節點間的網絡通信出現問題，請前往[Discord](https://discord.com/invite/qqJuwRb8Nh)與我們取得聯系。
{% endhint %}
