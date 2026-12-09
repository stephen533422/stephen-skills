---
name: commit
description: 依意圖把工作區變更拆成數個 commit 並逐個提交。當使用者要 commit、要拆分 commit、或要擬 commit message 時觸發。
allowed-tools:
  - Bash
  - PowerShell
  - Read
  - Grep
  - Write
  - AskUserQuestion
---

# Commit

**一個 commit 一個意義單位。** git 不是程式碼的 FTP，是歷史查閱的工具——切對了每一筆都能單獨回溯、單獨 revert、單獨 cherry-pick，一年後還讀得懂。

四段依序：**盤點** → **分組** → **確認** → **逐個提交**。確認過才動 `git add`；**commit 要使用者開口才做，push 要再一次明確要求。**

> **工作區只有一件事時，四段照跑，只是段二只分出一組。** 先盤點才知道是不是真的只有一件事。

---

## 安全守則（四段全程適用）

以下改編自 Claude Code 2.0 的 Git Safety Protocol。要違反任何一條，都先停下來問使用者。

- **不改 git config**：`user.name`、`user.email`、`core.hooksPath` 一律不碰。
- **不跑破壞性、不可逆的指令**：`push --force`、`reset --hard`、`checkout -- <檔>`、`restore`、`clean -f`、`branch -D`、`rebase` 都要使用者明確要求才做。段四的 `git reset`（不帶參數）只清 staging、不動工作區，不在此限。
- **不對 `main`／`master` force push**：使用者要求時，先講清楚後果，再確認一次。
- **不跳過 hook 與簽章**：`--no-verify`／`--no-gpg-sign` 要使用者明確要求才用。hook 擋下來就去修根因。
- **不用互動式指令**：`rebase -i`、`add -i`、`add -p` 在這個環境跑不了。拆 hunk 的做法見段四。
- **避免 `--amend`**：只有兩種情況才用——使用者明確要求，或 pre-commit hook 事後改了檔（見段四〈hook 改了檔案〉）。amend 前一律確認兩件事：作者是自己（`git log -1 --format='%an %ae'`），而且尚未 push。**絕不 amend 別人的 commit。**
- **不提交疑似機密的檔案**：`.env*`、`credentials.json`、`*.pem`、`*.key`、`*.pfx`，以及含密碼或 token 的設定檔。使用者指定要提交時，先警告再確認。
- **沒有變更就不建空 commit**：盤點完發現什麼都沒改，直接回報，不要硬生出一筆。

---

## 段一 · 盤點

- `git status --porcelain` 拿全貌；`git diff` 看未 staged，`git diff --staged` 看已 staged。
- **untracked 檔案 `git diff` 看不到**，逐個 `Read`。漏掉新檔是這一段最常見的失手。
- 使用者原本就 staged 的內容一併納入計畫，段四才敢清空 staging。
- 逐個 hunk 讀出「它在做什麼」**與「為什麼要改」**。why 讀不出來就去問或去翻單號——它是段二分組的依據，也是內文要寫的東西。fix 類一併讀出「原本的錯誤現象」與「錯誤根因」，內文的 `問題／原因` 就從這裡來。
- 行數大的機械式改動（formatter、批次 rename、import 重排）當場標記，它們幾乎一定要自成一組。
- 疑似機密的檔案（見〈安全守則〉）當場標記，預設列入〈本次不提交〉，段三時明講給使用者聽。
- `git log --format="%s%n%n%b" -20` 掃一眼，標題、內文、trailer 一起看。專案 log 明顯另有慣例（別的 type 用字、別的單號格式、英文標題、內文寫法）時，把兩種格式並陳問使用者要照哪邊，得到答覆再進段二。

**完成條件**：每一個變更檔案（含 untracked）都讀過；每一個 hunk 都寫得出「做什麼」與「為什麼」各一句。

---

## 段二 · 分組

切分準則：

- **意圖不混** — 順手修掉的 bug 自成一筆。**type 是給 reviewer 的定位訊號**：看到 `refactor` 就知道只要盯結構、行為該是一樣的；看到 `fix` 就直接找問題怎麼解的。兩種混在同一筆，這個訊號就沒了。
- **單號不混** — 不同 ticket 一定分開。
- **機械與手寫不混** — formatter、批次 rename、import 重排自成一組；混進邏輯變更會把 review 淹成雜訊。
- **依賴決定順序** — 被依賴的先（新增 util／型別 → 用到它的頁面）。每一個 commit 送出後專案都應該還能 build。
- **同一檔多意圖就拆 hunk** — 做法見段四。
- **切不動就別硬切** — 真的互相依賴、拆開會壞掉的變更留在同一組，在標題用 `;` 併述。

### 意圖清單

| 意圖 | 這一組裝什麼 | 內文骨架 |
|---|---|---|
| feat | 新增或修改功能 | `需求：` → `調整項目：` |
| fix | 修補 bug | `問題：` → `原因：` → `調整項目：` |
| refactor | 重構，行為不變 | 一段 why |
| perf | 效能改善 | `問題：` → `調整方式：` → `結果：`（前後數字） |
| style | 程式碼格式（縮排、空白、分號），不動邏輯也不改畫面 | 一段 why |
| docs | 文件與註解 | 一段 why |
| test | 只動測試 | 一段 why |
| chore | 建構、設定、依賴、輔助工具 | 一段 why |
| revert | 撤銷先前的 commit | 標題寫 `revert: <原標題> (回覆版本：<hash>)`，內文寫為何撤銷 |

這張表同時決定**切的顆粒度**、**標題的 type 用字**與**內文骨架**。

容易判錯的邊界：

- 修改、移除、停用既有功能 → `feat`（需求異動，不是 fix）。
- 只要是修正錯誤 → `fix`，不論多小。
- 畫面上看得到的排版調整 → `fix`，不是 `style`。
- 改寫法、行為不變 → `refactor`；改寫法**且**為了變快 → `perf`。
- 升級套件、工具版本 → `chore`。

### 訊息格式

```
[TICKET] type(scope): subject

<依 type 的內文骨架>

BREAKING CHANGE: <描述、原因、遷移方法>
```

**標題**

- 單行，結尾不加句號。長度照專案 log 的慣例；log 沒有明顯慣例時，全形算兩個字元、總長控制在 `50` 以內。
- `TICKET` 照專案自己的單號格式（如 `PROJ-526`、`114PROJ-72`）；單號不確定就問，或方括號整個省略直接寫 `type: subject`。
- `(scope)` 可選，寫影響範圍（模組或頁面名，如 `fix(表單統計):`）。專案 log 沒在用就省略。
- `subject` 以繁體中文為主，短英文亦可。

**內文** — 空一行後開始，每行 `72` 字元內，**只寫 diff 看不出來的**：為什麼要改、跟先前行為差在哪。

- 照意圖清單的骨架分段，段名後接編號條列；骨架沒有的 type 寫一段 why。
- `調整項目：` 依檔案分組：檔名獨立一行（basename、保留副檔名），底下編號條列「改了什麼、為什麼」，每檔從 1 起算；多個檔案之間空一行。
- 沒有 `調整項目` 的內文，末尾空一行補 `[資料夾][檔案1, 檔案2]`：去副檔名；位於 src 根層的直接寫 `[App, Types.d]`。
- 理由一眼看得出來的單檔小修只寫標題，內文整段省略。

**footer** — 只放 `BREAKING CHANGE:`，用於不相容的變動（API 簽名、設定格式、資料結構改了，呼叫端要跟著改）。沒有就整段省略。

訊息到內文（或 BREAKING CHANGE）為止，不附任何 trailer，包含系統預設會自動加上的 `Co-Authored-By`。

範例：

```
[PROJ-1335] fix(自訂表單): 修正離開頁面提醒誤跳

問題：
1. 進入新增頁面後沒做任何動作，離開仍跳提醒
2. 回到表單列表頁後，離開仍跳提醒

原因：
1. 自動建立空白題組時呼叫 sort_item，被當成使用者異動
2. 離開編輯頁時沒有取消 unload 監聽

調整項目：
FormEditor.tsx
1. 初始化時排除自動建立題組觸發的異動
2. 回上一頁時重設異動狀態並移除 unload 監聽

useUnloadGuard.ts
1. 新增 reset()，供離開頁面時清除監聽與異動狀態
```

```
style: 統一換行符號 CRLF to LF
```

### 每組寫出

`# ｜ 意圖 ｜ 檔案（或 hunk） ｜ 完整 message ｜ 前置組`

**完成條件**：每個 hunk 都歸到某一組或列在〈本次不提交〉；每組只有一個意圖；每組的內文都照該 type 的骨架填完、沒有空段（小修只寫標題除外）；組間順序已排，且照這個順序提交不會出現壞掉的中間狀態。

---

## 段三 · 確認

分組表整份貼給使用者，**含每一組的完整 message**。疑義——單號是哪一張、某段算 feat 還是 fix、某組要不要乾脆先別提交——用 `AskUserQuestion` 一次問完。

**分支安全也在這裡確認**：`git branch --show-current` 若落在預設分支（`main`／`master`／`dev/*`），先問要不要開新分支，開好再進段四。

**完成條件**：使用者已確認分組、每一則 message、以及要提交到哪個分支。

---

## 段四 · 逐個提交

依段二排定的順序，每組重複：

1. `git reset` 清空 staging（段一已把原有 staging 納入計畫，所以清空是安全的）。
2. `git add <該組檔案>`，逐個點名。**用明確路徑，不用 `git add .`／`-A`。**
3. `git diff --staged --stat` 對一次，檔案清單與計畫相符才提交。
4. 用段三確認過的 message 提交。**多行中文走 Bash heredoc**——PowerShell 把訊息交給 git 時會經過主控台編碼，中文有變亂碼的風險：

```bash
git commit -F - <<'EOF'
<段三確認過的完整 message，原樣貼入>
EOF
```

只有 PowerShell 可用時改單引號 here-string（`git commit -m @'` … 結尾 `'@` 須頂格），提交後用 `git log -1` 確認中文正常。

5. `git status` 確認這一筆真的提交成功，再進下一組。

### hook 改了檔案

hook 與簽章一律照跑。commit 沒過時依情況處理：

- **hook 擋下來**（lint、test 失敗）：修根因，重新 `git add` 再提交。不加 `--no-verify` 繞過。
- **hook 自動改檔導致 commit 失敗**（例如 formatter）：把改過的檔案重新 add 後**重試一次**；還是失敗就停下來回報。
- **commit 成功，但 hook 事後又改了檔**：先確認兩件事——(1) `git log -1 --format='%an %ae'` 是自己；(2) `git status` 顯示 ahead，代表尚未 push。兩者都成立才 `git add <檔>` 加 `git commit --amend --no-edit`；只要一項不成立，就另開新 commit。

### 拆 hunk

`git add -p` 是互動式的，這個環境跑不了。改走 patch，**檔案寫在 scratchpad**，repo 才不會多出未追蹤的 `.patch`：

```bash
git diff -- <檔案> > "$SCRATCH/x.patch"          # 編輯 patch，整段刪掉不屬於本組的 hunk
git apply --cached --check "$SCRATCH/x.patch"    # 先驗
git apply --cached "$SCRATCH/x.patch"
```

`$SCRATCH` 換成本次 session 的 scratchpad 絕對路徑。**整段 hunk 刪掉是安全的**（`@@` 行號各自獨立）；要動 hunk 內部的行，得一併把 `@@` 的行數改對，否則 `--check` 會擋下來。`--check` 失敗就重抓 diff 再編一次。

**完成條件**：每一組都已提交；`git log --oneline -<n>` 與計畫逐條對得上；`git status` 只剩〈本次不提交〉的內容；已回報給使用者。
