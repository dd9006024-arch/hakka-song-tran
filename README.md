# 山歌・字間 — 客語拼音與歌曲創作工作室

Vite + React 純前端單頁應用，提供客語拼音查找、六大腔調聲韻組合、多系統對照、AI 歌唱文字拼寫輔助，以及客語歌曲靈感提示卡。

## 本地啟動

```bash
npm install
npm run dev
```

正式建置輸出至 `dist/`：

```bash
npm run build
npm run preview
```

## 資料擴充

- `src/data/syllables.json`：代表音節資料，包含拼音、詞義、IPA、方音符號、通用拼音、白話字與簡明拼音欄位。依現有物件格式增加音節即可。
- `src/data/dialects.json`：腔調名稱及聲母、韻母選單。新增腔調時，加入唯一 `id`、`name`、`initials` 與 `finals`。
- 對照拼寫與聲調有腔調、字音差異；目前詞表是示例規模，白話字與方音符號等欄位應由熟悉客語音韻的編輯者逐筆校訂後再作正式教材使用。

文字轉換器以簡單、可預測的字串規則示範混合字元拼寫，並非 AI 語音辨識、字典或標準化轉寫。使用者可自行核對輸出。

## GitHub 與 Render 部署

先在 GitHub 建立空白 repository，然後於專案資料夾執行（將帳號及 repo 名稱換成自己的）：

```bash
git init
git add .
git commit -m "Initial Hakka song studio"
git branch -M main
git remote add origin https://github.com/<YOUR-ACCOUNT>/<YOUR-REPOSITORY>.git
git push -u origin main
```

在 Render 控制台選擇 **New → Static Site**，連結上述 GitHub repository。Render 會讀取 `render.yaml`：建置指令為 `npm install && npm run build`，發布目錄為 `dist`。確認設定後建立服務；之後推送至 `main` 即會觸發部署。
