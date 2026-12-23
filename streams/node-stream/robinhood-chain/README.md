---
description: 了解Robinhood Chain Sequencer Feed的適用場景、數據連續性、性能測試和接入方式。
metaLinks:
  canonical: ./
  alternates:
    - >-
      https://app.gitbook.com/s/jbyfG8gOgcdsK3wVxNdQ/streams/node-stream/robinhood-chain
---

# Robinhood Chain Sequencer Feed 接入指南

Robinhood Chain Sequencer Feed 是由 Robinhood Chain 排序器通過 WebSocket 推送的實時數據流。節點和交易系統可以通過它更早地接收已排序區塊數據、跟蹤最新鏈上狀態，並為套利、訂單流分析、量化交易、Sniping 和 Copy Trading 等延遲敏感型應用爭取更多處理時間。

Robinhood Chain 官方主網 Sequencer Feed 地址為：

```
wss://feed.mainnet.chain.robinhood.com
```

BlockRazor 提供與官方接入方式兼容的低延遲 Sequencer Feed 服務。

### BlockRazor Sequencer Feed 如何降低延遲？

BlockRazor 通過區域接入點、優化網絡路由和底層傳輸基礎設施，將 Robinhood Chain Sequencer Feed 數據交付給節點或客戶端。

對於 Node-required Feed，節點只需要在啟動配置中使用對應的 BlockRazor Feed URL。

### 性能測試與測試方法

BlockRazor 使用同一個測試客戶端，同時連接 Robinhood Chain 官方 Feed 與 BlockRazor Feed，並比較同一區塊的到達時間。

測試規則如下：

1. 在相同區域和測試環境中建立兩條 WebSocket 連接。
2. 按區塊匹配兩個 Feed 收到的數據。
3. 先收到區塊的 Feed 記為 `0 ms` 相對延遲。
4. 後收到區塊的 Feed 延遲為兩個接收時間戳之差。
5. 彙總 P50、P90、P95、P99、最大值和樣本數量。

你可以在 GitHub 上利用工具復現測試：

[BlockRazor Robinhood Feed Benchmark Tool](https://github.com/BlockRazorinc/robinhood-feed-speed)

### 常見問題

#### Robinhood Chain Sequencer Feed 是什麼？

Robinhood Chain Sequencer Feed 是由排序器通過 WebSocket 推送的實時數據流。它向節點和兼容客戶端提供最新的已排序區塊數據，使系統能夠比等待普通 RPC 查詢結果更早地跟蹤最新鏈上狀態。

#### BlockRazor 是 Robinhood Chain 官方 Feed 嗎？

不是。Robinhood Chain 官方 Feed 由 Robinhood Chain 提供。BlockRazor 提供與官方接入方式兼容的獨立低延遲服務，通過區域接入點和優化傳輸路徑改善數據交付速度與穩定性。

#### Benchmark 中的 0 ms 是否表示沒有延遲？

不是。`0 ms` 是相對延遲，表示該 Feed 在同一區塊的兩條測試連接中先到。它不表示數據從 Robinhood Chain Sequencer 到客戶端的絕對傳輸時間為零。
