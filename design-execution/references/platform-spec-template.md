# {平台名} 設計執行規範 — Template

> 這是平台規範檔的結構模板。依你的 Design System 各建一份：
> `backend.md`（後台）、`frontend.md`（前台）、`app.md`（APP），放在本 skill 的 `references/` 下。
> 內容越具體，AI 執行的準確度越高——目標是讓 AI「查表」，而不是「猜」。

---

## 檔頭資訊

> 適用平台：{平台描述，例：營運端後台（Admin / 管理介面）}
> Component Library：`{你的 Figma file key}`（{Library 名稱}）
> 設計稿參考：`{file key}` node-id: `{node-id}`（可選：一頁已完成、可取樣的標準頁面）

---

## 執行前 Checklist

- [ ] 頁面背景 Token：`{例：Surface/default/page}`（`{色碼}`）
- [ ] 內容區左右邊距：`{例：Spacing/L（24px）}`
- [ ] 已從參考頁取樣 Variable ID（見 SKILL.md Step 5.1）

---

## 色彩 Token 對照表

| 用途 | Token | 色碼（參考值） |
|------|-------|------|
| 頁面背景 | `{token}` | `{#hex}` |
| Card / 容器背景 | `{token 或「無 token，直填白」}` | `{#hex}` |
| 主要文字 | `{token}` | `{#hex}` |
| 次要文字 / Label | `{token}` | `{#hex}` |
| Brand 主色 | `{token}` | `{#hex}` |
| 分隔線 / Divider | `{token}` | `{#hex}` |
| Hover 背景 | `{token}` | `{#hex}` |

### 狀態色（Success / Info / Warning / Danger）

| 狀態 | 背景 Token | 文字 Token |
|------|-----------|-----------|
| Success | `{token}` `{#hex}` | `{token}` `{#hex}` |
| Info | `{token}` `{#hex}` | `{token}` `{#hex}` |
| Warning | `{token}` `{#hex}` | `{token}` `{#hex}` |
| Danger | `{token}` `{#hex}` | `{token}` `{#hex}` |

---

## 文字樣式對照表

| 用途 | Text Style | 字級 / 字重 | 文字色 Token |
|------|-----------|------------|--------------|
| 頁面標題 | `{style 名}` | `{例：20px / 600}` | `{token}` |
| 區塊標題 | `{style 名}` | `{…}` | `{token}` |
| 內文 | `{style 名}` | `{…}` | `{token}` |
| Caption / 說明 | `{style 名}` | `{…}` | `{token}` |

---

## 元件使用規則

| 元件 | 來源 | 使用規範 |
|------|------|---------|
| Button | Library instance | `{例：主要動作用 filled primary；切 variant 用 setProperties()}` |
| Input / Select | Library instance | `{例：一律用有 view-only 變體的新版 input}` |
| Icon | Library instance | `{例：一律用 Lucide 系列，不用手繪 icon；禁用 emoji}` |
| Dialog | Library instance | `{例：用 dialog 元件的 default / slot / pop-up 變體，不自建卡片}` |

---

## 圖層命名規範

- Frame：`{例：{區塊名}_{用途}，如 Table_OrderList}`
- 不留 Figma 預設名稱（Frame 1、Rectangle 2）
- `{其他團隊慣例}`

---

## 平台特有規則

`{例：後台 Table row 內部必須是 HORIZONTAL auto-layout；
Popover shadow 必須套 Effect Style；
RWD breakpoint 與 Variable Mode 對應表…}`
