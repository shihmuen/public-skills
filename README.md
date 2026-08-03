# Claude Skills for Product Designers

> Custom [Claude Code](https://claude.com/claude-code) skills built by a product designer, for design workflows — turning repetitive design-ops work (like writing PRD specs for engineers) into reusable AI workflows. Documentation is in Traditional Chinese; the skills themselves work in any language.

由產品設計師打造、給設計工作流使用的 Claude Code 自定義 Skills。
把設計師重複性高的工作（例如寫給工程師看的設計規格文件）變成可重複執行的 AI 工作流。

---

## Skills 一覽

| Skill | 用途 | 狀態 |
|-------|------|------|
| [`design-prd-spec`](design-prd-spec/) | 幫設計師撰寫給前端開發參考的設計規格 PRD：功能區塊規格、排序 fallback 鏈、Edge Case、API Contract | ✅ 可用 |
| [`design-execution`](design-execution/) | 用 AI 在 Figma 執行設計稿的標準流程：判斷平台與模式（新建 / 修改 / RWD）、載入平台規範、Token 全綁定、修改保護、內建 6 條驗收標準與 100% 綁定稽核腳本 | ✅ 可用（平台規範需依 template 自行撰寫） |

---

## 什麼是 Skill？

Skill 是 Claude Code 的「工作流說明書」——一個資料夾裡放著 `SKILL.md`（執行流程與規範）和 `references/`（模板、範例）。當你對 Claude 說出觸發關鍵詞（例如「幫我寫設計規格」），Claude 會載入對應的 Skill，照著裡面定義的流程、格式與寫作規範執行，而不是每次都從零發揮。

對設計師來說，可以把它想成 **Design System 的文件版**：把「好的做法」封裝成元件，之後每次產出都自動保持一致。

## 安裝方式

1. Clone 這個 repo：

   ```bash
   git clone https://github.com/shihmuen/public-skills.git
   ```

2. 把想要的 skill 資料夾複製到 Claude Code 的 skills 目錄：

   ```bash
   cp -R public-skills/design-prd-spec ~/.claude/skills/
   ```

3. 在 Claude Code 對話中說「幫我寫設計規格」即可觸發。

## 使用範例

`design-prd-spec` 的完整輸出範例請見 [example-wishlist-page.md](design-prd-spec/references/example-wishlist-page.md)——一份虛構電商「收藏清單頁」的設計規格，涵蓋區塊規格表、排序 fallback 鏈、Edge Case 與 API Contract。

## License

[MIT](LICENSE) — 歡迎自由取用、修改成你團隊的版本。
