# SSA、RTA 與 VTA：靜態分析如何建立 Typed Call Graph

SSA、RTA 與 VTA 經常一起出現在編譯器、程式分析器及靜態掃描工具中，但三者負責的問題不同：SSA 提供可分析的中間表示，RTA 從程式入口建立保守的可達呼叫範圍，VTA 再利用變數資料流縮小動態派發的可能目標。

| 分析技術 | 中文名稱 | 定義 | 運作方式 | 在靜態效能分析中的用途 | 特點與限制 |
| --- | --- | --- | --- | --- | --- |
| **SSA** | Static Single Assignment，靜態單賦值 | 編譯器與分析工具使用的中間表示法（Intermediate Representation, IR），也是 RTA、VTA 等高階分析的底層基礎。 | 每個 SSA value 只會被定義一次。原始碼中同一變數的多次賦值會轉換成不同 value，例如 `x1`、`x2`；控制流程交會處則以 `Phi` value 表達不同路徑匯入的可能值。 | 建立清楚的控制流與資料流，追蹤 interface value、參數、回傳值、method receiver、closure 和 function value 的來源與去向。 | 能明確連結值的定義與使用，但 SSA 本身不會判斷效能問題，也不表示某條控制流程在執行時一定會發生。 |
| **RTA** | Rapid Type Analysis，快速型別分析 | 用來建立全程式呼叫圖（Call Graph）及程式入口可達範圍的演算法。 | 從指定的 entrypoints 出發，找出可達函式、程式中可能實例化或使用的 concrete types，以及 interface method 可能呼叫的實作；未進入可達型別集合的實作可被排除。 | 從 HTTP server、worker、cron、consumer 等 production entrypoints 向下追蹤，判斷某個 handler、helper 或 repository 是否可能位於 production call path。 | 分析相對輕量且適合建立全域範圍，但結果是保守近似。函式「reachable」只表示靜態上存在路徑，不代表特定 request 一定會執行它。實際複雜度也取決於語言、實作及程式規模，不宜一概宣稱必為線性時間。 |
| **VTA** | Variable Type Analysis，變數型別分析 | 利用變數和值的資料流，進一步縮小 interface callsite 可能對應的 concrete implementations。 | 在 SSA value-flow graph 上追蹤物件如何經由賦值、參數、回傳值、receiver、field 或 function value 流動，推導某個變數在特定 callsite 可能包含哪些 concrete types。 | 將 `repo.Count(...)`、`cache.Get(...)` 等 interface call 連到可能的 MySQL、Redis、HTTP 或純記憶體實作，再沿 concrete method body 追蹤外部操作。 | 通常比單純 RTA 精確，但需要更多 CPU 與記憶體。Reflection、複雜 factory、callback、第三方程式庫或不完整 wiring 仍可能造成過度近似或 unresolved target。 |

## 三者如何協作

```text
原始碼
  ↓
SSA：建立可分析的控制流與資料流表示
  ↓
RTA：從指定 entrypoints 建立全域可達呼叫範圍
  ↓
VTA：依 value flow 縮小 interface call 的 concrete targets
  ↓
Terminal resolution：追蹤到 DB、Redis、HTTP 等外部操作
  ↓
產生需要進一步驗證的靜態候選
```

## Concrete target 是什麼

Go interface call 只描述 method contract，不直接指出執行哪個 method body：

```go
type MovieCounter interface {
	CountMoviesBySpecialID(id int64) (int64, error)
}

func CountAll(counter MovieCounter, ids []int64) {
	for _, id := range ids {
		_, _ = counter.CountMoviesBySpecialID(id)
	}
}
```

`counter.CountMoviesBySpecialID(...)` 的 concrete target 可能是：

- 每次執行 SQL 的 `MySQLMovieCounter.CountMoviesBySpecialID`；
- 查詢 Redis 的 `CachedMovieCounter.CountMoviesBySpecialID`；
- 只讀取本機 map 的 `InMemoryMovieCounter.CountMoviesBySpecialID`。

這些實作在 caller 看起來相同，但效能含義完全不同。RTA 和 VTA 的工作之一，就是找出特定 callsite 靜態上可能流入哪些 concrete implementations。

## Reachability 是什麼

Reachability 表示從指定的程式入口沿 call graph，靜態上是否存在到達某個函式或 callsite 的路徑：

```text
HTTP entrypoint
  → route handler
  → application use case
  → repository interface
  → concrete adapter
  → DB terminal
```

它可以協助排除只有測試使用的 helper、未接線的 duplicate adapter、停用的 worker，或不屬於掃描入口的獨立 command。

不過，`reachable` 不代表：

- 每一個 request 都會走到這條路徑；
- runtime branch condition 一定成立；
- 迴圈一定有很大的資料量；
- 外部操作一定會在每次 iteration 執行；
- 該路徑已經造成可觀測的效能瓶頸。

因此 SSA、RTA 與 VTA 能把單純的語法命中提升為具有型別、資料流及呼叫路徑依據的候選，但不能取代 query/call-count test、distributed trace、profile 或 benchmark 等 runtime evidence。
