# 晨間讀書快訊來源
日期：2026-12-16（America/New_York）

- Daniel T. Gillespie, **Exact stochastic simulation of coupled chemical reactions** (1977), *The Journal of Physical Chemistry*, 81, 2340–2361。[期刊原文](https://doi.org/10.1021/j100540a008)；[論文全文](https://www.dna.caltech.edu/courses/cs191/paperscs191/gillespie2.pdf)，見第三節、式（22）至（24）與圖 3。

## 核實範圍與限制
- 在模型中，各反應通道的傾向值相加決定下一次反應的平均等待時間；反應通道則按其傾向值占總和的比例抽樣。新增一條正傾向值的通道，若原有通道不變，平均等待時間縮短。
- 單向分解的單次軌跡由離散反應事件組成，平均值隨時間呈指數下降。這個平均值與確定性方程一致是該算例的性質，不應推廣到所有反應網路。方法的精確性是針對指定的均勻混合隨機模型與反應傾向值，不保證模型本身符合所有實驗條件。
