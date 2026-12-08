# 晨間讀書快訊來源
日期：2026-12-08（America/New_York）

- Jesse Davis and Mark Goadrich, **The Relationship Between Precision-Recall and ROC Curves**, 2006, ICML。[正式論文](https://doi.org/10.1145/1143844.1143874) · [作者公開技術報告](https://research.cs.wisc.edu/techreports/viewreport.php?report=1551)

## 核實範圍與限制
- 文章比較二元分類的 ROC 與精確率–召回率曲線，指出在類別高度不平衡時，後者較能揭示目標類別的分類表現。不是說 ROC 無效；精確率也會受目標類別比例變動影響。
- 垃圾信是獨立的假設例子。答案：召回率是 0/1，也就是 0%；因為沒有預測為垃圾信的案例，精確率在數學上未定義。
