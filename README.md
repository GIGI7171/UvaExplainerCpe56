# CPE56 題目圖解

CPE56 選集 56 題（14 組，每組 4 題）的學習網頁，內容包含官方原題頁面、關鍵句中英對照、解題思路、Python 逐行解說、逐步執行、線上執行、單字翻卡練習與語法速查。進度與單字熟記狀態存在瀏覽器的 localStorage。

## 內容

| 區塊 | 說明 |
|---|---|
| 總覽 | 14 組共 56 題，可依範圍、進度與用到的語法篩選 |
| 題目詳解 | 原題、讀懂題目、解題思路、程式解說、逐步執行、動手執行、易錯點、題目單字 |
| 單字練習 | 各題 PDF 中的單字，列表與翻卡兩種模式 |
| 語法速查 | 49 項 Python 語法，可直接試跑 |

## 來源

- 題目清單：<https://cpe.mcu.edu.tw/cpelist.php>
- 題目 PDF：<https://onlinejudge.org/>（UVa Online Judge）
- 清單頁 cpe56021（One-Two-Three）的連結指向 `11289.pdf`（內容為 Friend or Foe?），本站採用 UVa 12289 的 PDF
- 線上執行使用 [Pyodide](https://pyodide.org/)，由 jsDelivr 載入

## 本機執行

```bash
python -m http.server 8000
```

開啟 <http://localhost:8000/>。
