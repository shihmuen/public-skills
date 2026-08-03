---
name: design-execution
description: >
  設計稿執行 Skill。當使用者說「請幫我執行 XX 頁面設計稿」「幫我在 Figma 做 XX 畫面」
  「依照這份需求 md 執行設計」「幫我修改設計稿」「更新現有設計」「請幫我修改 UI」
  「必須符合設計系統」「必須符合我的驗收標準」時，使用此 skill。
  也包含 RWD 多尺寸需求：「幫我做 RWD 版本」「做響應式設計」「出不同尺寸」
  「做成手機版 / Tablet 版」「這個頁面要 responsive」時，同樣使用此 skill。
  自動判斷平台（後台 / 前台 Web / APP）與模式（新建 / 修改 / RWD 多尺寸），載入對應規範，在 Figma 中精確執行設計。
  關鍵詞：執行設計稿、做設計稿、修改設計稿、更新設計、修改 UI、Figma 執行、後台設計、前台設計、APP 設計、驗收標準、設計系統規範、RWD、響應式、多尺寸、breakpoint、手機版。
---

# Design Execution — 設計稿執行 Skill

## 使用說明

這個 skill 是產品設計師用 AI 在 Figma 執行設計稿的標準流程，涵蓋**新建**與**修改現有設計稿**兩種模式。
**所有設計稿執行任務都必須嚴格遵守這份 skill 的規範，不可依賴記憶或猜測。**

> 使用前請先依 `references/platform-spec-template.md` 撰寫你自己的平台規範檔
> （backend.md / frontend.md / app.md），填入你的 Design System 的 file key、Token 對照與元件規則。

---

## Step 0：判斷執行模式（新建 vs. 修改）

**先判斷是哪種模式，再走對應流程：**

| 關鍵字 | 模式 | 走哪個流程 |
|--------|------|-----------|
| 「建立」「新增」「做一個」「從零」 | **新建** | Step 1 → Step 6（標準流程） |
| 「修改」「更新」「調整」「改一下」「加上」「修改 UI」「符合設計系統」「符合驗收標準」 | **修改現有** | Step 1 → Step 2 → **Step 3M** → Step 5 → Step 6 |
| 「RWD」「響應式」「出不同尺寸」「做手機版 / Tablet 版」「多尺寸」 | **RWD 多尺寸** | Step 1 → Step 2（平台規範 **＋ RWD 規範**）→ Step 3 → Step 4 → 每尺寸各跑一次 Step 5.5 → Step 6 |

> 不確定時，看有沒有附 Figma URL 並指定 node-id：有 → 修改模式；無 → 新建模式。
> RWD 模式是疊加模式：先判斷平台載入對應規範，再疊加 RWD 規範（breakpoint 與 Variable Mode 對應、收合規則）。

---

## Step 1：判斷平台

讀取使用者給的需求 md 或描述，判斷屬於哪個平台：

| 關鍵字 | 平台 | 載入規範 |
|--------|------|---------|
| 後台、營運端、管理介面、Admin | **後台 Web** | `references/backend.md`（自行撰寫） |
| 前台、消費者端、商品頁、購物 | **前台 Web** | `references/frontend.md`（自行撰寫） |
| APP、手機、iOS、Android、行動端 | **APP** | `references/app.md`（自行撰寫） |

> 若需求 md 同時包含多個平台，分別列出各平台的執行計畫後再動作。

---

## Step 2：載入對應規範

根據 Step 1 的判斷，**必須先讀取對應的平台規範檔**，再進行任何 Figma 操作。
規範檔的結構見 `references/platform-spec-template.md`。

---

## Step 3：載入 Figma 前置 skill

**在執行任何 Figma 寫入操作前，必須先載入 Figma MCP 的前置 skill（如 `figma-use`）。**
這是寫入操作的強制前置步驟，跳過會導致操作失敗。

---

## Step 3M：修改模式專用 — 先讀再動

> **只有「修改現有設計稿」才需要這個步驟，新建模式跳過。**

修改前必須先讀取現有節點，避免蓋掉 Token 或打亂結構。

### 3M-1：掃描現有節點結構

```js
// 用 get_metadata 取得目標 Frame 的完整圖層結構
// 回傳：node id、名稱、類型、子節點
```

確認以下資訊再動手：
- [ ] 目標節點的 **node-id** 是什麼
- [ ] 該節點現在是否已有 **Variable 綁定**（不要覆蓋現有 token）
- [ ] 是 **Component Instance** 嗎？（instance 某些屬性不能直接改，需先確認）
- [ ] Auto Layout 方向與 padding 目前設定值

### 3M-2：確認修改範圍

只改「需求說要改的部分」，其他保留。**不要整個重建。**

| 修改類型 | 正確做法 |
|---------|---------|
| 改文字內容 | 找到 TEXT 節點 → `node.characters = '...'` |
| 換元件 props（Button color 等）| 找到 Instance → `setProperties({...})` |
| 加新元件 | `createInstance()` → `appendChild()` |
| 改顏色 | `setBoundVariableForPaint()` 綁新 Variable |
| 改間距 | `setBoundVariable('itemSpacing', var)` |
| 刪除節點 | `node.remove()` |

### 3M-3：修改模式的特有陷阱

⚠️ **不要對 Component Instance 直接改子節點 fill/font**
→ 先用 `setProperties()` 改 variant props，不行才考慮 `detachInstance()`（會失去 Library 連結）

⚠️ **改完要驗證**
→ 每改一個區塊就用 `get_screenshot` 或 `get_metadata` 確認結果，不要一次改完才發現有問題

⚠️ **不要在已有 Variable 綁定的節點上直接填色碼**
→ 先 `getBoundVariables()` 確認有沒有綁定，有的話用 `setBoundVariableForPaint()` 換 variable，不是直接 `fills = [...]`

---

## Step 4：執行前確認

在動 Figma 之前，向使用者說明執行計畫：

```
【執行計畫確認】
平台：[後台 / 前台 / APP]
規範版本：[載入的 reference 檔名]
目標 Figma 檔：[檔案名稱 / file key]
建立位置：[Page 名稱 / Frame 位置]

執行步驟：
1. 建立 Frame（尺寸：XXX）
2. 套用背景 Token：XXX
3. 建立 [區塊名稱]
   - 使用元件：[元件名稱 / node-id]
   - Token：[列出主要 token]
4. ...

需要我確認後再開始嗎？
```

> 若使用者已說「直接做」或「不用問我」，可跳過此步驟。

---

## Step 5：執行 Figma 操作

依照對應平台規範，每個節點**建立時當下立刻綁定**，不等到最後才補：

### 5.1 執行前先取樣 Variable ID

從**同檔案已完整綁定的元素**取樣，建立本次設計稿的 Variable 對照表：

```js
// 取樣已知節點的 boundVariables，拿到 Variable ID
const node = figma.currentPage.findOne(n => n.id === 'KNOWN_BOUND_NODE_ID');
return {
  fills: JSON.stringify(node.boundVariables?.fills),
  paddingLeft: JSON.stringify(node.boundVariables?.paddingLeft),
  itemSpacing: JSON.stringify(node.boundVariables?.itemSpacing),
};
```

每次設計前，**必須從當前 Figma 檔案的已綁定節點取樣 Variable ID**，不可使用記憶中的舊 ID 或 hardcode。Token ID 會因檔案不同而異。

| 用途 | Token 名稱（範例，依你的 Design System 替換） | 取樣來源（當前檔案） |
|------|-----------|---------|
| 主文字色 | `Text/neutral/default` | 任何 cell 主標題文字 |
| 次文字色 | `Text/disabled/default` | 任何 caption/sub 文字 |
| 頁面背景 | `Surface/default/container lowest` | Content Area 的 fills |
| 白色容器 | `white` | Table 或 Card 的 fills |
| 邊框顏色 | Border stroke color variable | Table Header 的 strokes |
| **邊框粗細** | **Border/stroke weight variable** | **Table Header 的 strokeWeight** |
| Spacing（各級距） | Spacing tokens | Filter Bar itemSpacing、cell padding 等 |

### 5.2 每個節點建立時，同步綁定所有屬性

**絕對不 hardcode** 以下屬性：

| 屬性 | 應綁定 | API 方法 |
|------|--------|---------|
| `fills`（色彩）| Color Variable | `setBoundVariableForPaint(paint, 'color', v)` |
| `strokes`（邊框色）| Color Variable | 同上 |
| `strokeWeight`（邊框粗細）| Stroke Weight Variable | `node.setBoundVariable('strokeWeight', v)` |
| `textStyleId` | Text Style | `node.textStyleId = 'S:...'` |
| `paddingLeft/Right/Top/Bottom` | Spacing Variable | `node.setBoundVariable('paddingLeft', v)` |
| `itemSpacing`（gap）| Spacing Variable | `node.setBoundVariable('itemSpacing', v)` |
| `topLeftRadius` 等 | Border Radius Variable（若有）| `node.setBoundVariable('topLeftRadius', v)` |

> ⚠️ **`layoutSizingHorizontal/Vertical = 'FILL'` 必須在 `appendChild()` 之後才設定。**
> ⚠️ **`setBoundVariable()` 必須在 `appendChild()` 之後才呼叫。**

### 5.3 元件與結構規則

1. **元件從 Library 拖入**，不手繪 Button / Input / Select / Icon
2. **所有容器使用 Auto Layout**（方向、align、gap、padding 都設定）
3. **圖層命名**按團隊規範（見 Step 6 與平台規範檔）
4. **互動狀態**標注（若需求有提到）

---

## 驗收標準（新建與修改模式均適用）

> 每次執行完成前，以下 6 條全部通過才算完成，缺一不補不回報。

| 項目 | 標準 |
|------|------|
| **A. Token 綁定** | 顏色（fills / strokes）、邊框粗細（strokeWeight）、間距（padding / gap）、Border Radius 全部綁定對應 Variable；Token ID 從**當前 Figma 檔案**取樣，不 hardcode |
| **B. 文字樣式** | 所有 TEXT 節點套用 Text Style ID，文字色綁定 Color Variable |
| **C. 元件來源** | Button / Input / Select / Badge / Icon 等必須來自 Library（Component Instance），不可手繪；切換 variant 用 `setProperties()`，不 detach |
| **D. Auto Layout** | 所有容器套用 Auto Layout，FILL sizing 在 `appendChild()` 後設定；無 absolute position（overlay 除外）|
| **E. 修改保護** | 修改模式下，只改需求指定範圍；有 Variable 綁定的節點不直接填色碼，用 `setBoundVariableForPaint()` 換 variable |
| **F. 圖層命名** | 依團隊圖層命名規範，不留 Figma 預設名稱（Frame 1、Rectangle 2 等）|

---

## Step 5.5：【強制】完整 Token 綁定稽核

> ⚠️ **回報前必做，100% 綁定才算完成。**

執行以下稽核腳本，輸出各類別的綁定率與例外清單：

```js
const ca = figma.currentPage.findOne(n => n.id === 'CONTENT_AREA_ID');

// TEXT 節點
const allText = ca.findAll(n => n.type === 'TEXT');
const textReport = {
  total: allText.length,
  unboundStyle: allText.filter(n => !n.textStyleId || n.textStyleId === '').length,
  unboundFill: allText.filter(n => !n.boundVariables?.fills?.length).length,
};

// FRAME / RECT 節點
const allFrames = ca.findAll(n => n.type === 'FRAME' || n.type === 'RECTANGLE');
const framesWithFill = allFrames.filter(n => n.fills?.length > 0);
const framesWithStroke = allFrames.filter(n => n.strokes?.length > 0);
// 有 padding 的 frame
const framesWithPadding = allFrames.filter(n =>
  n.layoutMode && n.layoutMode !== 'NONE' &&
  (n.paddingLeft > 0 || n.paddingTop > 0)
);
const framesWithGap = allFrames.filter(n =>
  n.layoutMode && n.layoutMode !== 'NONE' && n.itemSpacing > 0
);

const frameReport = {
  fillTotal: framesWithFill.length,
  unboundFill: framesWithFill.filter(n => !n.fills[0].boundVariables?.color).length,
  strokeTotal: framesWithStroke.length,
  unboundStrokeColor: framesWithStroke.filter(n => !n.strokes[0].boundVariables?.color).length,
  unboundStrokeWeight: framesWithStroke.filter(n => !n.boundVariables?.strokeWeight).length,
  paddingTotal: framesWithPadding.length,
  unboundPadding: framesWithPadding.filter(n =>
    !n.boundVariables?.paddingLeft && !n.boundVariables?.paddingTop
  ).length,
  gapTotal: framesWithGap.length,
  unboundGap: framesWithGap.filter(n => !n.boundVariables?.itemSpacing).length,
};

return { textReport, frameReport };
```

**目標：unboundXxx 全部為 0（或附說明的例外）**

### 例外處理規則

找不到完全對應 Token 時：

| 情況 | 處理方式 |
|------|---------|
| 品牌特例色（無對應 Token 的 Badge 等） | 保留 hardcode，在回報中列出，等設計系統補充 |
| 間距值（如 6px、10px）無精確 Token | 選最近的 Spacing Token 套入（四捨五入原則） |
| 元件 Instance 內部節點 | 用 `setProperties()` 改 variant，不直接改子節點 |

回報格式：
```
✅ Text Style 綁定：X/X
✅ Text Color Variable：X/X
✅ Frame Fill Variable：X/X
✅ Frame Stroke Color Variable：X/X
✅ Frame Stroke Weight Variable：X/X
✅ Frame Padding Variable：X/X
✅ Frame Gap Variable：X/X
⚠️ 例外：[節點名稱] → [原因]
```

---

## Step 6：執行完成回報

完成後向使用者報告：

```
【執行完成】
✅ 已建立：[Frame 名稱]
✅ 套用 Token：[列出主要 token]
✅ 使用元件：[列出元件]
⚠️ 待確認：[有疑問的地方]
⚠️ 尚未完成：[需求中未執行的部分，說明原因]
```

---

## 常見判斷規則

- 元件找不到 node-id → 用 `get_metadata` 搜尋 Component Library
- Token 名稱記不住 → 查你的 Design System token 對照文件
- 設計稿有不確定的地方 → 先問使用者，不要自己猜
- 同一個元件連用多次 → 用 `copy` 操作，不要重新插入

---

## Figma 檔案索引

在你的平台規範檔中維護一份自己的檔案索引，格式如下：

| 平台 | 用途 | File Key |
|------|------|---------|
| 後台 Component Library | 後台元件、Icons | `（你的 file key）` |
| 前台 Design System | 前台 Variables、UI Kits | `（你的 file key）` |
