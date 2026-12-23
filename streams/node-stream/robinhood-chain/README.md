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

BlockRazor 通過區域接入點、優化網絡路由和底層傳輸基礎設施，將 Robinhood Chain Sequencer Feed 數據交付給節點或客戶端。详见 [Benchmark](https://docs.blockrazor.io/tc/streams/node-stream/robinhood-chain/sequencer-feed#benchmark)。

### 常見問題

#### Robinhood Chain Sequencer Feed 是什麼？

Robinhood Chain Sequencer Feed 是由排序器通過 WebSocket 推送的實時數據流。它向節點和兼容客戶端提供最新的已排序區塊數據，使系統能夠比等待普通 RPC 查詢結果更早地跟蹤最新鏈上狀態。

#### BlockRazor 是 Robinhood Chain 官方 Feed 嗎？

不是。Robinhood Chain 官方 Feed 由 Robinhood Chain 提供。BlockRazor 提供與官方接入方式兼容的獨立低延遲服務，通過區域接入點和優化傳輸路徑改善數據交付速度與穩定性。

#### Benchmark 中的 0 ms 是否表示沒有延遲？

不是。`0 ms` 是相對延遲，表示該 Feed 在同一區塊的兩條測試連接中先到。它不表示數據從 Robinhood Chain Sequencer 到客戶端的絕對傳輸時間為零。
