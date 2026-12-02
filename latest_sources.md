# 晨間讀書快訊來源
日期：2026-12-02（America/New_York）

- Wander et al., **CatTSunami: Accelerating Transition State Energy Calculations with Pre-trained Graph Neural Networks**，2024 年預印本。[原文／表 3、5](https://arxiv.org/html/2405.02078#S6.SS6)

## 核實範圍與限制
- 同一個 31M Equiformer v2、同一類表面轉移反應、以所有評估案例為分母。採 0.1 eV 判準時，純 ML 為 44.2%，ML 搭配反應物、產物與過渡態各一次 DFT 單點計算為 56.9%。
- 此指標比較的是相對於 DFT 的活化能，且成功規則有接受較低能障的條件。這不是實驗速率測量，也不是對稱的速率誤差界限。
- 回想題答案：固定溫度及 Arrhenius 前因子時，活化能估得過高會使估算速率偏低。
