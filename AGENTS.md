# Liquid Glass Header Spec 規則

- 本 repo 是 Module Spec git
- 產品為 LiquidGlassHeaderTemplate
- module id 為 `no1_liquid_glass_header`
- 本 repo 是已註冊空殼

## 多層配對

- Product git 承載產品元資訊
- Design git 尚未建立
- 本 repo 承載公開行為規格
- Impl git 承載 React Native 模板
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 內容邊界

- 空殼狀態屬於預期
- 公開 API 變動時補規格
- 使用方式變動時補規格
- 元件行為變動時補規格
- Model 規格放入 `no1_data_models/`
- View 規格放入 `no2_screens/`
- Logic 規格放入 `no3_logics/`

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- 所有 Spec 改動使用 `code-spec`
- Markdown 改動使用 `doc-markdown`
- 行為變動要檢查 Impl
- 跨層 branch 名稱必須一致
- 配對 commit 內容必須一致

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
