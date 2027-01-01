# 晨間讀書快訊來源
日期：2027-01-01（America/New_York）

## 回顧：一次長模擬，還是多次短模擬？
Bernhard Knapp、Luis Ospina、Charlotte M. Deane，**Avoiding False Positive Conclusions in Molecular Simulation: The Importance of Replicas**（2018），*Journal of Chemical Theory and Computation* 14，6127–6138。[期刊原文](https://doi.org/10.1021/acs.jctc.8b00391)｜[PubMed 摘要](https://pubmed.ncbi.nlm.nih.gov/30354113/)

## 核對依據與限制
- 圖 3D 與對應正文：研究團隊針對一條含 10 個胺基酸的短肽，從 100 次重複模擬中隨機抽組，比較兩組對平均氫鍵數的估計。每組的模擬總時間都固定為 2,000 奈秒。
- 每組取 1 條 2,000 奈秒的軌跡時，組間平均差距為 0.32 個氫鍵；改取 5 條各 400 奈秒時為 0.27；取 20 條各 100 奈秒時為 0.20。這是不同重複模擬的比較，不是把同一條長軌跡切成 20 段。
- 差距縮小指的是再現性提高，不代表氫鍵數減少，也不直接衡量與實驗值的偏差。短軌跡可能都沒取樣到慢速變化，因而看似一致。選擇重複次數與單次長度時，仍要看關心的物理過程。
