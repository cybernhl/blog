# Research Output Directory (Multi-Identity & Multi-Site Architecture)

## 🏗️ 架構規則 (Architectural Rules)

此目錄採用「站點-主題-內容」三層級架構，以支援多身份與多站點發佈。

### 1. 站點層級 (Site Level)
- 路徑格式：`research/{Identity}_{SiteName}_site/`
- **規則**：每個站點資料夾必須是一個獨立的 **Git Submodule** (對應一個 GitHub Pages Repository)。
- **用途**：隔離不同帳號或不同用途的發佈端。

### 2. 主題層級 (Topic Level)
- 路徑格式：`research/{Site_Directory}/{Topic_Name}/`
- **規則**：文章必須按主題分類存放於站點目錄內的子目錄中。
- **用途**：在同一個 Blog/Wiki 中區分不同的研究專題。

### 3. 內容層級 (Content Level)
- 檔案格式：`YYYYMMDD_Title.md`
- **規則**：必須包含 YAML Frontmatter (title, date, site, topic 等)。

---

## ⚠️ 嚴格禁令 (Strict Prohibitions)
- **禁止直接在 `research/` 根目錄存放 Markdown 研究文件。**
- **禁止在站點目錄的根層級直接存放 Markdown 研究文件。**
- 所有研究輸出必須嚴格遵守上述階層。
