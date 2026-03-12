# Render Mobile Site

這個資料夾是最小可部署版本，只保留 Render 上線需要的檔案。

## 要 push 的檔案

- `index.html`
- `render.yaml`
- `README.md`
- `assets/icons/LOGO.svg`
- `assets/icons/marquee.svg`
- `assets/icons/money.svg`
- `assets/icons/cash-box.svg`
- `assets/icons/product-sm.svg`
- `assets/icons/coin.svg`
- `assets/icons/magnifier.svg`

## Render 佈署方式

1. 建立新的 GitHub repo
2. 將這個資料夾內容 push 到新 repo root
3. 在 Render 選 `Blueprint` 或 `Static Site`
4. 若用 `Blueprint`，Render 會讀取 `render.yaml`
5. 部署完成後，手機直接打 Render 網址即可
