# 我的技術部落格

用 Jekyll 製作、部署在 GitHub Pages 的部落格。不需要自己編譯，push 到 GitHub 後會自動產生網站。

## 第一次設定

1. 在 GitHub 建立一個新的 public repo，例如 `Aiagent-blog`。
2. 把這個資料夾的所有檔案上傳到 repo。
3. 修改 `_config.yml`：`title`、`author`、`url`（改成 `https://<你的帳號>.github.io`）、`baseurl`（repo 名稱，例如 `/Aiagent-blog`）、`portfolio_url`。
4. repo 的 **Settings → Pages**：Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
5. 等一兩分鐘，網站會出現在 `https://0301kenny.github.io/Aiagent-blog/`。

## 新增文章

1. 複製 `_drafts/new-post-template.md` 到 `_posts/`。
2. 檔名改成 `年-月-日-英文網址.md`，例如 `_posts/2026-12-20-my-new-post.md`。
3. 修改開頭的標題、日期、標籤，寫內文。
4. commit 並 push，網站會自動更新。首頁、標籤頁、上下篇連結和 RSS 都會自動產生。

圖片放在 `assets/images/`，文章裡用 `![說明]({{ '/assets/images/檔名.png' | relative_url }})` 引用。

## 在自己電腦預覽（選用）

```bash
bundle install
bundle exec jekyll serve
```

然後打開 http://localhost:4000/Aiagent-blog/
