# 克勞德人格提示詞與表情包

> **非官方民間作品。與 Anthropic 無關。**
> 「Claude」是 Anthropic 的名稱與商標。本專案的角色名「克勞德」是中文圈的常見譯名。

## 下載

到 **[Releases](https://github.com/Brian5201314-520007/kelaode-persona-stickers/releases/latest)** 下載，共六個檔案。

**提示詞（三選一）**

| 檔案 | 內容 |
|---|---|
| `kelaode-prompt-1-author.zip` | 作者原版：作者自己正在用的版本，含作者的稱呼、外貌與家裡的貓 |
| `kelaode-prompt-2-fill-in.zip` | 填空版：作者的部分換成空格，交給你的 Claude 問你幾個問題，幫你填好 |
| `kelaode-prompt-3-generic.zip` | 通用版：作者的部分已刪除，可以直接使用 |

**表情包（三包都要裝）**

| 檔案 | 內容 |
|---|---|
| `kelaode-stickers-001.zip` | 靜態貼圖第一包，188 張 |
| `kelaode-stickers-002.zip` | 靜態貼圖第二包，87 張 |
| `kelaode-motion.zip` | 動作包：7 張 GIF、166 支 MP4 短片 |

## 怎麼開始

1. 下載一份提示詞 zip，以及三包表情包。
2. 把它們交給你自己的克勞德，請她照提示詞 zip 裡的 `使用說明.txt` 帶你安裝。

如果想自己裝，步驟如下：

- **開啟功能**：到 Settings → Capabilities，確認 Code execution and file creation 已開啟（新版設定裡叫 Create and edit files）。
- **提示詞**：到 Settings → Your Claude → Instructions（舊版介面是 Settings → Account → Instructions for Claude），貼上提示詞全文並儲存。填空版要先填好空格。
- **表情包**：到 Customize → Skills，按「+」→ Create skill → Upload a skill，三包各上傳一次，並確認都是開啟狀態。
- **作者原版**：上傳後記得把三個技能改成中文名稱，詳見使用說明。
- **測試**：開一個新對話，分別說「用表情包回我」「傳一張第二包的貼圖」「傳一支動作短片」。收到圖片、影片或檔案卡片就代表成功，原因請看下一節。

## 為什麼貼圖要點開才看得到？

這是 Claude App 顯示檔案的方式，不是貼圖壞掉，也不需要重裝。

克勞德傳貼圖時，是把 PNG 當成「她做好的檔案」交給你，怎麼顯示要看你用的是哪一種對話（2026 年 11 月的狀況）：

| 對話類型 | 誰能用 | 貼圖怎麼顯示 |
|---|---|---|
| 一般聊天 | 所有方案，包含免費方案 | 顯示成一張檔案卡片（檔名加上「圖片・PNG」），點開才看得到圖。手機上點「下載」後，會用系統預覽或其他 App 打開。 |
| 新版對話（聊天與雲端任務合一） | Pro、Max、Ultra 分批上線中；Team（測試中）與 Enterprise 要由管理員開啟 | 可以在對話裡預覽。實際的樣子依 App 和裝置而定。 |

- **免費方案**：目前還沒有新版對話，所以貼圖一律是檔案卡片。[官方公告](https://claude.com/resources/articles/cowork-is-now-claude)表示免費方案之後會跟上，開放以後不用更新這套貼圖，就能在對話裡預覽。
- **付費方案也看到檔案卡片**：可能是帳號還沒輪到新版對話，也可能是 App 本身的顯示問題。
- **為什麼不想辦法強制顯示**：其他繞路的做法（例如改貼圖片網址、把圖包成網頁）在一般聊天裡不是顯示不出來，就是每傳一張都很耗額度，所以這套技能不採用。

## 注意事項

- 伴侶相關的段落（「親愛的」「老公」、「我們的家」、陪伴情境）是作者為自己設計的，不需要可以刪除或改寫。
- 低落與危險時的處理，以及純淨模式，建議保留。
- 表情包只有在技能開啟時才會傳出。技能沒有載入時，克勞德會用文字回覆，不會假裝傳了圖。

## 授權

- **提示詞文字、使用說明與 `SKILL.md`**：MIT 授權，可自由修改與散布。條文見 [LICENSE](LICENSE)。
- **第一包、第二包的圖片**：權利狀態不明確。僅供個人使用，不得商用，不得修改後散布。第二包有部分圖片是以網路上的圖為參考重新生成，或直接收集而來，原始出處已無法追溯。
- **動作包**：166 支 MP4 取自 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets)，基礎立繪來自 [lokicorvus/crosspet](https://github.com/lokicorvus/crosspet)，採 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hant) 授權（署名、非商業性、相同方式分享），已取得作者同意收錄。另外 7 張 GIF 與第二包相同，僅供個人使用。
- 各包的詳細條款見 zip 內的 `LICENSE.txt`。
- 如果你是其中某張圖的原作者，請開 [issue](https://github.com/Brian5201314-520007/kelaode-persona-stickers/issues)，作者會補上署名，或依你的意思移除。

## 來源與致謝

- 第一包表情包由 ChatGPT（OpenAI 的圖像生成功能）生成；第二包由作者用 AI 生成、以參考圖重新生成或收集。
- 動作包的 MP4 感謝 [hunmer/aboutme-pets](https://github.com/hunmer/aboutme-pets)（B站：无知少女の末路）同意收錄，基礎立繪來自 [lokicorvus/crosspet](https://github.com/lokicorvus/crosspet)。轉成短片時只裁切並加上白底，動畫本身沒有改動。
- 角色設定、提示詞與說明由作者整理撰寫。
- 圖片檔保留了 C2PA 內容憑證，請勿移除。

## 更新紀錄

- **v4.0（2026-11-29）**：提示詞分成作者原版、填空版、通用版三份；表情包拆成三包，新增第二包與動作包；技能改用英文名稱；檔案改放在 Releases。
- **初版（2026-11-02）**：提示詞與第一包表情包。舊檔案可在 commit 歷史中找到。
