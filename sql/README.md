# 大型資料庫 SQL 效能優化：從 Infra、DB 到 Code 的分層解法

大型資料庫的效能問題，很少能靠「補一個 Index」永久解決。當資料量成長到千萬、上億列後，真正需要回答的是：

1. 使用者需要的資料語意是什麼？一定要即時、精確嗎？
2. 成本發生在 CPU、I/O、Lock、Network、Connection Pool，還是應用程式記憶體？
3. 應該減少掃描量、減少執行次數、改變資料來源，還是直接改變產品契約？

本文將解法分為三層：

- **Infra Layer**：讓資源、拓撲與流量不成為瓶頸。
- **DB Layer**：讓資料庫用更少的 rows、I/O 與 lock 完成工作。
- **Code Layer**：避免應用程式要求不必要、無上限或語意錯誤的查詢。

核心原則是：**先定義正確性、Freshness 與延遲預算，再選技術；不要先選技術，再替結果找理由。**

---

## 1. 先建立效能問題的觀測模型

不要只看 API latency。一次慢請求至少要能拆成：

```text
Request latency
├── Queue / connection-pool wait
├── Network round trips
├── DB parse / plan time
├── Lock wait
├── DB execution
│   ├── rows examined
│   ├── index / table pages read
│   ├── temporary table / sort
│   └── CPU
├── Result transfer
├── Application decode / allocation
└── Response serialization
```

### 最低限度應蒐集的證據

| 類別 | 指標或工具 | 要回答的問題 |
|:---|:---|:---|
| API | p50、p95、p99、timeout rate | 是普遍慢還是 tail latency？ |
| Pool | active、idle、wait count、wait duration | SQL 慢，還是請求在等 connection？ |
| Query | normalized SQL、calls、mean/max time | 哪一類 SQL 消耗最多總時間？ |
| Plan | `EXPLAIN`、`EXPLAIN ANALYZE` | 走哪個 index？估算與實際 rows 差多少？ |
| Scan | rows examined / rows returned | 是否掃了大量最後不用的資料？ |
| I/O | buffer hit ratio、physical reads | 慢在 cache miss 還是 CPU/掃描？ |
| Lock | lock wait、deadlock、long transaction | 是否被別的 transaction 阻塞？ |
| Resource | CPU、IOPS、latency、memory、swap | 資源是否飽和？ |
| Runtime | allocations、GC、serialization | DB 回得快，但應用程式處理很慢？ |

量測時必須固定 dataset、query parameters、tenant、版本與 cache state。至少分開記錄：

- **Cold run**：資料頁與結果尚未進 cache。
- **Warm run**：重複請求後，buffer pool 或應用快取已命中。
- **Steady state**：接近真實併發與讀寫混合比例。

只展示 warm cache 的最佳數字，通常無法代表部署後的 p95/p99。

---

## 2. 三層優化地圖

| Layer | 常見解法 | 最適合處理 | 無法單獨解決 |
|:---|:---|:---|:---|
| Infra | 垂直擴充、Read Replica、Connection Pool、Proxy、分片、限流、Resource Isolation | 容量、流量尖峰、讀寫隔離、單點資源飽和 | 語意錯誤、O(N) 查詢、不必要 JOIN |
| DB | Index、Query Plan、Partition、Statistics、Materialized View、Schema/資料型態 | 掃描、排序、JOIN、聚合、資料定位 | 不必要的產品需求、重複查詢、錯誤 cache contract |
| Code | Query rewrite、Batch、Cache、Bounded query、Pagination、Approximation、Async snapshot | 查詢次數、資料來源、延遲上界、降級 UX | 底層 I/O 飽和、錯誤 index、DB 拓撲限制 |

通常最有效的方案會跨兩層以上。例如：

```text
Code：把四個 COUNT 合併成一個 conditional aggregate
DB：建立符合 filter + order 的複合 index
Infra：將報表讀流量導向 replica，限制最大併發
```

---

## 3. Infra Layer：先保護容量與隔離故障

### 3.1 垂直擴充不是錯，但要知道買到什麼

- 更多 RAM：提高 buffer pool 命中率，減少 physical I/O。
- 更快 NVMe / Provisioned IOPS：降低 random read、flush latency。
- 更多 CPU：改善大量 predicate、aggregation、compression 與並行查詢。
- 更高網路頻寬：改善大型 result set、replication 與備份。

垂直擴充適合快速解除資源飽和，但不會改變查詢複雜度。掃描一億列的 SQL 即使從 30 秒降到 10 秒，仍然會隨資料成長再次惡化。

### 3.2 Read Replica 與讀寫分離

適合：

- 報表、後台查詢、搜尋與非強一致讀取。
- 避免昂貴讀取與 OLTP 寫入競爭 CPU、I/O、buffer pool。

必須處理：

- Replication lag 與 read-your-writes。
- Failover 後 topology 變更。
- Replica 不是無限容量；把壞 SQL 複製到十台機器只是在放大成本。

對需要最新寫入結果的頁面，可採 sticky-primary window：寫入後短時間讀 primary，其餘讀 replica。

### 3.3 Connection Pool 與 Admission Control

Connection 越多不代表 throughput 越高。過多併發 SQL 會造成：

- CPU context switching。
- Buffer pool thrashing。
- Lock contention。
- 大量 query 同時建立 temporary table。

應設定：

- 每服務與每 workload 的 pool 上限。
- 取得 connection 的 timeout。
- 報表與線上交易使用不同 pool 或 semaphore。
- 每類昂貴 query 的 concurrent limit。
- Queue 已滿時快速拒絕或降級，不讓 latency 無限堆積。

### 3.4 Proxy、Routing 與 Workload Isolation

可依 workload 將查詢導向不同資源：

```text
OLTP read/write      → Primary
一般唯讀             → Read Replica
後台報表 / ETL       → Analytics Replica / Warehouse
全文搜尋             → Search Engine
高頻 point lookup    → Cache
```

這不是單純搬運 SQL，而是承認不同 workload 需要不同 storage engine 與資源模型。

### 3.5 Partitioning 與 Sharding

只有在 partition pruning 或 shard routing 能顯著縮小資料範圍時才有效。

適合的 partition key 通常具備：

- 查詢幾乎總會帶入，例如日期、tenant、region。
- 資料分布不會嚴重傾斜。
- 可以管理 retention、archive 與 partition lifecycle。

常見誤區：

- 沒帶 partition predicate，仍然掃全部 partitions。
- 選 tenant 作 shard key，但少數大 tenant 形成 hot shard。
- 跨 shard JOIN、排序、交易與 unique constraint 變得昂貴。

Partition/Sharding 是容量與拓撲決策，不應拿來替代一個正確的複合 index。

---

## 4. DB Layer：減少資料庫真正做的工作

### 4.1 Index 的核心：不是「有沒有」，而是能否縮小工作集合

Index 的主要價值是：

- 快速定位 rows。
- 提供排序順序，避免額外 sort。
- Cover query，減少回表。
- 支援 JOIN lookup 與 uniqueness。

### 複合 Index 的基本思路

假設查詢為：

```sql
SELECT id, user_id, created_at
FROM reward_logs
WHERE tenant_id = ?
  AND status = ?
  AND created_at >= ?
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

候選 index：

```sql
CREATE INDEX idx_reward_logs_tenant_status_created_id
ON reward_logs (tenant_id, status, created_at DESC, id DESC);
```

設計順序通常是：

1. 高頻且必要的 equality predicates。
2. range predicate。
3. order / group 所需欄位。
4. 視成本加入 covering columns。

但不要機械套用「選擇性最高放最前」。還要考慮實際 query family、leftmost prefix、排序、資料分布與 index reuse。

### Index 不一定有效的情況

- 回傳比例過高，optimizer 判斷 table scan 更便宜。
- 對欄位套 function，造成 non-sargable predicate。
- 隱式型別轉換或 collation 不一致。
- `LIKE '%keyword%'` 無法使用一般 B-Tree 前綴。
- 複合 index 欄位順序不符合查詢。
- Statistics 過期，optimizer 誤估 cardinality。
- 需要掃完整 index 才能得到精確 `COUNT(*)`；index 比 table 小，但仍是 O(N)。

### Index 的成本

- 每次 INSERT/UPDATE/DELETE 都要維護。
- 佔用記憶體與儲存空間。
- 增加 page split、write amplification 與 vacuum/maintenance 成本。
- 相似 index 太多會讓 optimizer 與維運更複雜。

新增 index 前至少要證明：目標 query 的 plan、rows examined 與 latency 改善，而且寫入成本可接受。

### 4.2 Query Rewrite

### 移除 cardinality-neutral JOIN

以下條件同時成立時，JOIN 通常不需要出現在 count query：

- JOIN 只提供畫面裝飾欄位。
- Joined key 唯一，不會 fan-out。
- `LEFT JOIN` 不會排除 base rows。
- `WHERE` predicate 不引用 joined table。

```sql
-- 慢：count 也帶入 nickname JOIN
SELECT COUNT(*)
FROM orders o
LEFT JOIN users u ON u.id = o.user_id
WHERE o.tenant_id = ?;

-- 較佳：count 只讀 base table
SELECT COUNT(*)
FROM orders o
WHERE o.tenant_id = ?;

-- Page query 保留 JOIN
SELECT o.*, u.nickname
FROM orders o
LEFT JOIN users u ON u.id = o.user_id
WHERE o.tenant_id = ?
ORDER BY o.id DESC
LIMIT 20;
```

不能看到 count 裡有 JOIN 就直接刪除。`INNER JOIN`、一對多 JOIN，或 joined-table predicate 都可能改變 cardinality。

### 合併多次聚合掃描

```sql
-- 四次掃描
SELECT COUNT(*) FROM mode_logs WHERE mode = 'a';
SELECT COUNT(*) FROM mode_logs WHERE mode = 'b';
SELECT COUNT(*) FROM mode_logs WHERE status = 'failed';
SELECT COUNT(*) FROM mode_logs WHERE status = 'success';

-- 一次 conditional aggregate
SELECT
  SUM(CASE WHEN mode = 'a' THEN 1 ELSE 0 END) AS mode_a,
  SUM(CASE WHEN mode = 'b' THEN 1 ELSE 0 END) AS mode_b,
  SUM(CASE WHEN status = 'failed' THEN 1 ELSE 0 END) AS failed,
  SUM(CASE WHEN status = 'success' THEN 1 ELSE 0 END) AS success
FROM mode_logs
WHERE tenant_id = ?;
```

這能減少 round trips 與重複掃描，也能讓四個數字來自同一個 statement snapshot。

### 避免 Load All → 在應用程式聚合

不要為了算總和或分類數，把全部 matching rows 載入應用程式：

```text
DB rows → Network → Decode → Heap allocation → GC → Application aggregate
```

應改成 DB aggregate，只傳回固定大小的結果。這同時降低 DB-to-app network、記憶體與 GC 壓力。

### 4.3 Statistics、Approximate Count 與模糊值

資料庫引擎維護的 table/index statistics，通常可以非常便宜地提供 row estimate。它適合：

- 無篩選的 paginator total。
- 使用者接受「約 N 筆」。
- estimate freshness 與誤差可被觀測。

它不適合：

- 日期、tenant 之外的業務 predicates。
- `COUNT(DISTINCT user_id)`。
- latest-per-user、去重、JOIN 後 row set。
- 金額、成功數等必須精確的業務指標。

模糊值必須攜帶 provenance：

```json
{
  "total": 104000000,
  "totalSource": "table-statistics",
  "approximate": true,
  "measuredAt": "2026-08-10T08:00:00Z"
}
```

前端應顯示「約 1.04 億筆」，不能顯示成精確的「共 104,000,000 筆」。

### 4.4 Materialized View / Summary Table / Scheduled Snapshot

適合以下情況：

- 查詢昂貴但結果維度低，例如每日、tenant、status。
- 可以接受分鐘或小時級 freshness。
- request path 需要穩定低延遲。

必須設計：

- Producer 的重跑與 idempotency。
- Snapshot version、generated_at、source watermark。
- Miss、stale、producer failure 時的行為。
- Backfill 與 reconciliation。
- 多 tenant 中單一 tenant 失敗時，不能拖垮整輪更新。

不要把 snapshot miss 偽裝成 `0`；應回 pending、stale 或 unavailable。

---

## 5. Code Layer：控制查詢需求、次數與最壞情況

### 5.1 Bounded Exact Query

精確查詢不代表可以無限執行。每種查詢應有明確 budget：

```text
Page query budget       300 ms
Paginator count budget  750 ms
Business aggregate      5 s
Offline reconciliation  5 min
```

超過 budget 後：

- 取消 query，必要時確認 DB session 中的查詢也被終止。
- Page rows 與 total 分開處理時，可保留 page rows。
- total 回 unavailable，不回 `0`。
- 記錄 surface、tenant、query shape、deadline 與 fallback decision。

Timeout 只是保護機制，不是優化本身；它把「無限慢」改成「可預期地降級」。

### 5.2 Pagination：避免越翻越慢

大型資料表應優先使用 keyset/cursor pagination：

```sql
SELECT id, created_at, payload
FROM events
WHERE tenant_id = ?
  AND (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

相較於：

```sql
LIMIT 50 OFFSET 1000000;
```

Keyset pagination 不需要掃過並丟棄前面一百萬列。但它不適合任意跳頁，因此 API/UX 可能需要從 page number 改為 next cursor。

### 5.3 Batch、DataLoader 與避免 N+1

```text
錯誤：20 rows × 每 row 查 user、role、status = 61 次 SQL
較佳：page query + users IN (...) + roles IN (...) = 3 次 SQL
```

可以使用：

- JOIN：適合 cardinality 明確且 result 不膨脹。
- Batch `IN` query：適合跨 repository enrichment。
- Request-scoped DataLoader：合併同一 request 內重複 key。
- Denormalized read model：適合高頻讀、低維度顯示資料。

### 5.4 Cache 與暖快取

暖快取可以非常快，但設計必須包含 cold path。

### Cache-Aside

```text
Read cache
├── Hit  → return value + provenance
└── Miss → bounded DB query
           ├── success → populate cache
           └── timeout → unavailable / stale-if-error
```

適合 point lookup、低維度 aggregate、熱門固定查詢。不適合未正規化的任意 filters，否則會形成高 cardinality cache keys。

### 熱點預熱與 Background Refresh

- 部署前或啟動後預熱已知 hot keys。
- TTL 加 jitter，避免同時失效。
- Singleflight / distributed lock，避免 cache stampede。
- Logical expiration：先回舊值，背景刷新。
- 設最大 stale age，不能無限提供舊資料。

### 快取不能取代 Query Rewrite

如果 miss path 仍是一條會掃億級資料的 SQL，cache expiry 或 Redis 故障時就可能把 DB 打垮。正確順序通常是：

1. 先消除不必要 JOIN、重複掃描與 load-all。
2. 對剩餘 SQL 加入 index 與 execution bound。
3. 再根據 hit rate、freshness 與 cold-miss 成本決定是否 cache。

### 5.5 改變 API 與 UX 契約

有些產品根本不需要精確總數。替代方案包括：

- 只回 `hasNext`。
- Infinite scroll。
- 顯示「10,000+」。
- 顯示 approximate total。
- 先回 page rows，total 非同步補上。
- 總數暫不可用時停用任意跳頁，但保留下一頁。

這通常比維護一個昂貴、低價值的精確 count 更合理。

---

## 6. Count / Aggregate 的決策政策

```text
先定義數字的業務語意
        ↓
是否為無篩選、純物理列數？
   ├─ 是 → 新鮮 statistics / estimate
   │        └─ UI 標記 approximate + measuredAt
   └─ 否
       ↓
能否移除 neutral JOIN、合併掃描、改善 index？
       ↓
執行 bounded exact SQL
   ├─ 在 budget 內 → exact
   └─ 超時
       ├─ 穩定、低維度 aggregate → scheduled exact snapshot/cache
       ├─ 高維度 filter → total unavailable / hasNext
       └─ 非必要數字 → 從 API/UX 移除
```

### 分類範例

| 數字 | 建議來源 | 原因 |
|:---|:---|:---|
| 無篩選列表總列數 | Table statistics | 便宜，近似值通常足夠 |
| 日期窗內交易筆數 | Bounded exact | 全表 estimate 無法回答 predicate |
| Unique users | Exact aggregate / snapshot | 與 physical rows 不等價 |
| 每位使用者最新一筆 | Bounded exact / exact snapshot | 不能拿 table row estimate 代替 |
| 每日營收 | Exact scheduled snapshot | 業務數字需精確，維度穩定 |
| 搜尋結果總數 | Approximate / capped / omit | 精確 count 常比取第一頁更貴 |

---

## 7. 優化的建議執行順序

### Phase 1：建立可重現基線

1. 固定 production-shaped dataset 或 snapshot。
2. 固定 query、tenant、filters 與版本。
3. 分別量 cold、warm、steady-state。
4. 記錄 p50/p95/p99、plan、rows examined、I/O、lock、pool wait。

### Phase 2：先做低風險結構改善

1. 消除 N+1。
2. 移除 count 中的 neutral JOIN。
3. 合併重複 aggregates。
4. 不要 load all rows 到應用程式。
5. 修正 non-sargable predicates 與型別轉換。

### Phase 3：Index 與資料庫設計

1. 依真實 query family 設計複合 index。
2. 用 `EXPLAIN ANALYZE` 驗證 estimates 與 actual rows。
3. 清除重複或低價值 index。
4. 視需求採 partition、read model 或 materialized view。

### Phase 4：改變資料來源與契約

1. 對純列數使用 statistics。
2. 對穩定 aggregate 使用 scheduled snapshot。
3. 對熱門固定 key 使用 cache + refresh。
4. 對高維度 predicate 使用 bounded exact 或 withholding total。

### Phase 5：在真實負載驗收

1. 相同 snapshot 執行 before/after。
2. 至少比較 warm 與 cold path。
3. 驗證單請求 latency，也驗證併發下 throughput 與 DB saturation。
4. 驗證 cache miss、stale、timeout、replica lag 與 partial failure。
5. 部署後持續觀測 regression，而不是只保存一次 benchmark。

---

## 8. 常見失敗模式

### 「慢 SQL 就加 Index」

如果產品要求的是全表精確 count，index 最多降低每列讀取成本，不能消除完整掃描。應先問 total 是否真的需要精確。

### 「有 Cache 就不需要修 SQL」

Cache miss、過期或故障時，壞 SQL 會同時被大量請求觸發，形成 cache stampede。

### 「COUNT 裡的 JOIN 全部移除」

JOIN 可能會排除 rows、產生 fan-out 或承載 predicate。只有證明 cardinality-neutral 才能移除。

### 「Timeout 後回 0」

`0` 是業務數字，不是錯誤狀態。應回 unavailable、pending 或省略欄位。

### 「只量 Warm Cache」

Warm benchmark 會隱藏 cold start、cache stampede、buffer eviction 與 failover 後行為。

### 「只看單次最快值」

平均值與最佳值會隱藏 tail latency。至少看 p50、p95、p99 和 max，並觀察 timeout rate。

### 「優化 SQL，卻不驗證結果集合」

效能改善必須同時驗證：

- Row identities 相同。
- Filters 與排序相同。
- Aggregate 值相同。
- Approximate / exact provenance 正確。
- Empty、duplicate、NULL、orphan rows 等 dirty shapes。

---

## 9. Review Checklist

### Infra Layer

- [ ] CPU、I/O、memory、network，真正飽和的是哪一項？
- [ ] Connection pool 是否有 wait？上限是否反而造成 DB 過載？
- [ ] 報表是否應隔離到 replica／warehouse？
- [ ] Replica lag 與 failover 行為是否可接受？
- [ ] Partition/shard key 是否真的能 pruning/routing？
- [ ] 是否有限流、bulkhead 與 overload degradation？

### DB Layer

- [ ] `EXPLAIN ANALYZE` 的 actual rows 與估算是否接近？
- [ ] Predicate 是否 sargable？
- [ ] 複合 index 是否同時服務 filter、order、join？
- [ ] Index 是否造成不可接受的寫入成本？
- [ ] Count 是否含不影響 cardinality 的 JOIN？
- [ ] 多個 aggregate 是否能合併成一次掃描？
- [ ] Statistics 是否新鮮？模糊值是否語意等價？
- [ ] 是否產生 temporary table、filesort 或大量回表？

### Code Layer

- [ ] API 真的需要精確 total 嗎？
- [ ] Query 是否有 deadline／server-side execution limit？
- [ ] Timeout 是否被錯誤轉成 `0`？
- [ ] 是否有 N+1 或 load-all-then-aggregate？
- [ ] Pagination 是否應改成 cursor？
- [ ] Cache cold miss 是否安全？是否有 stampede protection？
- [ ] Cache value 是否帶 version、freshness、provenance？
- [ ] UI 是否區分 exact、approximate、stale、pending、unavailable？

---

## 10. 總結

大型資料庫的 SQL 優化，不應從「要加哪個 Index」開始，而應依序回答：

1. **需要什麼數字與一致性？**
2. **成本真正發生在哪裡？**
3. **能否減少 rows、JOIN、掃描次數與 round trips？**
4. **精確查詢能否被合理地 bounded？**
5. **可否改用 statistics、snapshot、cache 或不提供 total？**
6. **在 cold、warm 與真實併發下是否都成立？**

好的優化不是讓某次 SQL 跑得最快，而是在正確性、延遲、Freshness、資源成本與失敗行為之間，建立一套可量測、可降級、可持續治理的政策。
