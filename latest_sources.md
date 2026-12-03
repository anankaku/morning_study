# 晨間讀書快訊來源
日期：2026-12-03（America/New_York）

- Alexandru Niculescu-Mizil and Rich Caruana, **Predicting Good Probabilities with Supervised Learning**, ICML 2005。[會議原文](https://icml.cc/Conferences/2005/proceedings/papers/079_GoodProbabilities_NiculescuMizilCaruana.pdf)

## 核實範圍與限制
- 論文比較八個分類問題。校準前後表現較好的模型並不完全相同；這是當時資料集與評估方法下的比較，不是通用排名。
- 第 2.1 節說明以獨立校準資料或樣本外預測擬合校準器。分類排序與機率校準回答的是不同問題。
- 回想題答案：這組假設性案例的預測機率為 80%，觀察頻率為 60%，所以模型對這一組報得太高。單一小樣本的差距不足以證明模型整體失準。
