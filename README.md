# YouTube 頻道營運 YouTube Channel Operations

YouTube 標題縮圖包裝檢查、留存覆盤、章節、留言分類、Shorts 引流同 YPP 進度追蹤；適用於各類影片頻道經營。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- YouTube 標題縮圖包裝檢查、留存覆盤、章節、留言分類、Shorts 引流同 YPP 進度追蹤；適用於各類影片頻道經營。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/youtube_channel_operations/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我覆盤呢集嘅包裝同留存，搵最大流失點。」
- 「Audit this channel and give me the single most worthwhile fix.」

## 限制同安全邊界
- 唔接 YouTube Data API／OAuth、唔自動登入發布；數據只用 Studio 匯出檔同公開頁面。
- 唔標題黨、唔買假訂閱／觀看、唔誤導縮圖；AI 生成內容照平台規定披露。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

YouTube channel operations: title/thumbnail packaging checks, retention reviews, chapters, comment triage, Shorts funnels and YPP progress tracking.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Audit this channel and give me the single most worthwhile fix.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
