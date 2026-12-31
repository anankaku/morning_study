# 晨間讀書快訊來源
日期：2026-12-31（America/New_York）

## 回顧：從什麼時候開始算平均？
John D. Chodera，**A Simple Method for Automated Equilibration Detection in Molecular Simulations**（2016），*Journal of Chemical Theory and Computation* 12，1799–1805。[期刊原文](https://doi.org/10.1021/acs.jctc.5b00784)｜[公開全文與圖 4](https://pmc.ncbi.nlm.nih.gov/articles/PMC4945107/)

- 捨去太少資料，初始狀態可能使平均值偏離平衡值；捨去太多，剩下的資料又太少。式 14 對每條軌跡比較不同起算點，選擇從該點到結尾所估計的有效樣本數最大的那一段。自相關會影響估計，不能只數剩下幾筆。
- 圖 4 比較 500 次液態氬模擬，每條軌跡長 2,000 τ。對約化密度的平均值而言，固定捨去開頭 100–200 τ 時，均方根誤差最低。逐條自動選起點的整體誤差接近這個最低值，並非每條軌跡都勝過固定起點。這段時間不是通用設定。

## 限制
Finlay Clark、Daniel J. Cole、Julien Michel，**Robust Automated Truncation Point Selection for Molecular Simulations**（2025 年卷期，2024 年線上發表），*Journal of Chemical Theory and Computation* 21，88–101。[期刊原文](https://doi.org/10.1021/acs.jctc.4c01359)｜[摘要](https://pubmed.ncbi.nlm.nih.gov/39715001/)

- 這項後續研究以結合自由能計算的結果為藍本，產生合成時間序列，測試多種方法。受測方法都無法可靠辨識取樣不足，因此找到起算點不等於證明系統已達平衡。
