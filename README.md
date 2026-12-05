# 專題：壓縮感知 + 深度學習的適應性取樣

目前方向（2026-12-01 meeting 後）：結合 G（成本正規化 pixel innovation）與 H（VGG 語意特徵 innovation），
以 SSIM / LPIPS 評估增益；影像分類方向已放棄。目標：MLSP / ICIP 論文。

## 結構
| 資料夾 | 內容 |
|---|---|
| papers/ | SIB-ACS 主文與補充、JPIM（僅本機，已由 .gitignore 排除） |
| slides/ | Lab meeting 簡報 1110、1117、1124（請自行放入原始 .pptx） |
| notes/ | 進度摘要、meeting 紀錄 |
| src/ | 取樣分配、評估程式 |
| results/ | 每張影像的指標 CSV |
| figures/ | matplotlib / MATLAB 繪圖輸出 |

## 待補
- [ ] slides/ 原始簡報
- [ ] notes/目前專題進度20261126.md
- [ ] src/ 程式、環境版本、權重來源與 commit
- [ ] results/ 原始數據與產生指令
