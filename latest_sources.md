# 晨間讀書快訊來源
日期：2026-12-09（America/New_York）

- Robert Tibshirani, **Regression Shrinkage and Selection Via the Lasso**, 1996, *Journal of the Royal Statistical Society: Series B* 58(1), 267–288。[原始論文](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x)

## 核實範圍與限制
- 原文以係數絕對值總和為限制，最小化殘差平方和。部分係數可以恰為零，但並非每次擬合都有零係數；選出的特徵也不是因果結論。
- 回想題：係數為零的特徵不直接影響這個線性模型的預測。若多個特徵提供相近資訊，未被選中不等於沒有預測價值。
