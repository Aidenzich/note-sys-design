# 告警偵測與去重的權衡：Trace-based 偵測、採樣互動與 Incident 去重

本篇是 [Synthetic Monitoring 告警設計](README.md) 的互補篇。

- 前者談 **主動探測（probe）**：系統定期去「敲門」，產生一連串 pass/fail 樣本。
- 本篇談 **被動偵測（trace / log / metric）**：服務出錯時「自己記帳」，偵測層事後查詢統計；並延伸到 **採樣（sampling）如何拖累偵測** 以及 **通知的去重（dedup / threading）策略**。

核心觀念先講：一條告警管線可拆成四層，**每層的旋鈕與擁有者都不同**，設計時要對準層次，別把「偵測靈敏度」跟「通知去重」混為一談。

```text
[1] 服務 SDK 埋點 + 採樣  →  [2] Collector（可再採樣）  →  [3] 告警規則引擎（偵測：何時 fire）  →  [4] 投遞層（去重 / threading / enrichment）
```

---

## 1. 兩種偵測資料來源

| 面向 | 主動探測 (Probe / Synthetic) | 被動帳本 (Trace / Log / Metric) |
|:---|:---|:---|
| 資料怎麼來 | 監控系統**自己送請求**、記錄結果 | 服務**出錯時自己寫紀錄**，偵測層事後查 |
| 樣本型態 | 一連串「通過/失敗」樣本流 | 資料庫裡的事件/計數，無天然「第幾次」 |
| 能不能算「連續 N 次」 | **天生可以**（樣本本來就一次次） | 不行（只會數總量），要另寫邏輯 |
| 看到什麼 | 完整外部路徑（DNS→TLS→GW→App） | 服務內部實際發生的錯（含 trace 細節） |
| 盲點 | 只證明「這條路徑此刻不通」，非 process 掛 | 只看到「被記錄/被採樣到」的部分 |
| 受採樣影響 | 否（每次探測都真的送） | **是**（見 §3） |
| 成本 | 每次探測都打一次真實請求 | 幾乎零額外請求，但吃儲存/查詢 |

> 常見誤會：「偵測到錯誤後系統會不會重打一次那個請求？」——**被動 trace 不會**。失敗請求早就發生過一次（真實流量），偵測層只是**翻它留下的紀錄**，不會用相同 token/header/body 重放。會真的送請求的是 probe，且送的是**固定健康檢查**，不是重放使用者失敗的那筆。

---

## 2. 偵測判定 Pattern 權衡表（核心）

以「服務的 5xx 錯誤」為例，偵測「何時該報」的常見判定方式：

| Pattern | 語意（何時 fire） | 抓得到 | 容易漏 / 噪音 | 對採樣敏感度 | 實作成本 | 適用 |
|:---|:---|:---|:---|:---|:---|:---|
| **Presence**（門檻=1） | 視窗內出現 ≥1 個錯 | 任何一個真錯誤 | 一次性瞬斷也報 | **高**（採到才算） | 純調參 | 低量、想抓每個錯 |
| **數量門檻**（count ≥ N） | 視窗內 ≥ N 個錯 | 有量的錯誤爆發 | 低量但真實的錯被埋掉 | **最高**（門檻×採樣率相乘） | 純調參 | 高量服務、只在意爆發 |
| **連續 N 次評估** | 連續 N 個評估週期都看到錯 | **持續**的錯誤 | 過濾一次性抖動 | 中（採到一次持續即可） | **需改規則邏輯** | 想濾瞬斷、又不靠量 |
| **多時間桶 / 分布** | 視窗切小格，多格都有錯 | 錯誤「有分布」而非同一瞬爆完 | 過濾單點突刺 | 中 | **需改查詢 SQL** | 想分辨持續 vs 尖峰 |
| **M-of-N / Failure Ratio** | N 次中失敗率 ≥ 門檻 | 間歇但顯著的失敗 | 需先去重樣本，否則被放大 | 中 | 中 | probe 類最常用 |
| **Metric-based（counter rate）** | 5xx 計數器 rate ≥ 門檻 | 準確的錯誤率 | 看 metric 是否 pre-sampling | **低**（若計數在採樣前） | 中（需有對應 metric） | 想脫離採樣、要準 |
| **SLO Burn Rate** | 錯誤預算消耗速度 ≥ 門檻 | 真正影響 SLO 的錯 | 需先定義 SLO/SLI | 低 | 高 | 成熟 production |

**關鍵取捨：靈敏度 ↔ 噪音。** 往「Presence」走抓得全但雜；往「數量門檻/SLO」走安靜但漏低量。**「連續 N 次 / 多時間桶」是折衷**：不靠「量」而靠「持續性」濾掉一次性瞬斷——但這兩者在「數總量」型的規則上**不是現成旋鈕，要動 code**。

---

## 3. 採樣 × 偵測的互動（最常被忽略的坑）

若 trace 在**服務 SDK 端 head-sampling**（例如只留 10%），那麼「數 trace 裡的 5xx」本身就被低估。與數量門檻**相乘放大**：

```text
實際需要的真錯誤量 ≈ 門檻 / 採樣率
例：門檻=5、採樣=10%  →  要 ~50 個真 500 / 5 分鐘才會報
```

> 這不是「兩個採樣率互相覆蓋」——只有**一個採樣**（進庫時），但它**同時拖累偵測與 enrichment**（查不到未被採樣的那筆 trace）。enrichment 通常 fail-open（查不到就純文字投遞），所以真正的風險在**偵測漏抓**。

| 應對 | 準確度 | 噪音 | 成本 | 備註 |
|:---|:---|:---|:---|:---|
| 提高數量門檻 | 更漏 | 更低 | 純調參 | 跟採樣同方向惡化，通常不是你要的 |
| 降門檻 / Presence | 抓更多（採到的） | 更高 | 純調參 | 只是「在被稀釋的數字上放寬」，仍受採樣限制 |
| **Tail-sampling：一律保留 error** | **高**（錯誤全留） | 低 | 改 collector 設定 | **首選**：SDK 送 100% → collector 對成功機率採樣、錯誤全保 |
| **Metric-based 告警** | 高（若 metric pre-sampling） | 低 | 需確認 metric 產生位置 | 計數器多在採樣前聚合 → 不被稀釋 |
| SLO burn rate | 高 | 低 | 高 | 治本但需先建 SLO |

**原則：偵測準確度不該綁在被採樣的資料上。** 想「不漏錯」→ 上游改「**保留所有 error 的 tail sampling**」，或改用 **pre-sampling 的 metric**；否則不管門檻怎麼調，都在跟採樣賽跑。

---

## 4. Incident 去重 / Threading 策略（權衡表）

**去重 ≠ 偵測過濾**，是兩件不同的事：
- **偵測過濾**（§2/§3）：決定「這值不值得報」。
- **去重 / threading**：同一個 incident 反覆 fire 時，**不要重複洗版**。

| 策略 | 行為 | 洪水風險 | 可讀性 | 複雜度 |
|:---|:---|:---|:---|:---|
| **無去重** | 每次 fire 一則新訊息 | **高**（規則每 N 分鐘重發 → 洗版） | 差 | 最低 |
| **精確 occurrence 去重** | 完全相同的一次發生才抑制 | 中（flapping 仍多則） | 中 | 低 |
| **穩定 incident key + threading** | 同一 incident 的所有 fire/resolve 收進**同一串**（root + thread 回覆） | **低** | 好（一問題一串） | 中 |
| **Coalesce：更新 root + 累計** | 首則之後**更新首則**（「仍在燒，累計 47 次」） | 最低 | 最好 | 高 |

**穩定 incident key 是關鍵設計**（等同 Alertmanager grouping、Sentry 的 issue vs event）：

```text
incidentKey   = hash(alertname + service + environment + alert_kind + 類專屬維度)   → 決定 threading（同 incident 一串）
occurrenceKey = hash(fingerprint + status + startsAt + endsAt)                      → 決定精確去重（同一次發生才抑制）
```

- **用語意維度當穩定 key**（而非每次評估都會變的 fingerprint）→ 根治「每次 re-fire 都開新 root」的洪水。
- **粒度是旋鈕**：incidentKey 含 `operation`/`status_code` → 每個失敗端點一串（較細）；拿掉 → 每個 service 一串（較粗）。
- **限制**：threading 只是「把重複收進同一串」，不是「壓縮」。flapping / 長事件仍會在串內週期性附回覆——真正的解在**上游 hysteresis**（§2 的連續 N 次）或 **Coalesce 更新 root**。

---

## 5. 分層責任：想改「某個行為」該動誰

| 想改的行為 | 該動哪一層 | 具體 |
|:---|:---|:---|
| 採樣率、保留 error | 服務 SDK / Collector | SDK sampler 或 collector `tail_sampling` policy |
| 何時該 fire（門檻 / 連續 / 分布 / SLO） | **告警規則引擎的設定/產生器** | 產生規則的自動化程式（SQL、matchType、window、threshold） |
| 同 incident 不洗版 / threading / enrichment | **投遞層** | 送 Slack 前的去重、thread、附 trace 的元件 |

> 常見誤區：想「讓告警別漏低量錯」卻跑去改投遞層——**投遞層是 fire 之後才登場**，它不知道也不決定「何時 fire」。偵測靈敏度要改的是**規則引擎那層**（第三方引擎如 SigNoz/Prometheus 通常是**設定**它、不是改它原始碼；改的是你自己產生規則的程式）。

---

## 6. 選型建議

- **低量 / 開發團隊、想抓每個真錯**：`Presence（門檻=1）` + `穩定 incident key threading`（保證不洗版）+ 上游 `保留 error 的 tail sampling`（否則採樣讓 Presence 也失準）。
- **會抖的服務、怕一次性瞬斷**：`連續 N 次 / 多時間桶` 取代純數量門檻（不靠量、對採樣 robust）。
- **高量 production**：`Metric-based / SLO burn rate` + `Coalesce 更新 root`。
- **一句話**：**偵測靠「持續性」而非「被採樣的量」；去重靠「穩定 incident 身分」而非「每次都變的 fingerprint」。**

---

## References

- 互補篇：[Synthetic Monitoring 告警設計：從單次失敗到 M-of-N 與 SLO Burn Rate](README.md)
- Google SRE Book — Monitoring Distributed Systems / Alerting on SLOs
- OpenTelemetry — Tail-based sampling（`tail_sampling` processor：以 policy 保留 error/slow trace）
- Prometheus Alertmanager — Grouping（`group_by` / `group_wait` / `group_interval` / `repeat_interval`）
