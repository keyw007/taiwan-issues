# 議題攤開來｜查核了再說

台灣公共議題事實研究網站（Astro + GitHub Pages）。

## 新增內容

- 議題文章：放進 `src/content/issues/`，格式依「文章模板」。
- 單篇查核：放進 `src/content/checks/`，格式依「查核報告模板」。
- 查核方法頁：`src/pages/method.md`。
- 更正紀錄頁會自動彙整每篇文末的「更正紀錄」表格。
- 暫不公開的文章，在 front matter 加 `draft: true`。

## 本機預覽

```
npm install
npm run dev
```

推上 `main` 分支後，GitHub Actions 會自動建置並發布到
https://keyw007.github.io/taiwan-issues/
