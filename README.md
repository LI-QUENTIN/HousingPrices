# Housing Prices Prediction

本项目基于 [Kaggle House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) 数据集，构建并优化多种回归模型，对房价进行预测。

## 技术栈

- **编程语言**: Python 3
- **数据处理**: pandas, numpy
- **可视化分析**: matplotlib, seaborn
- **统计分析**: scipy, statsmodels
- **机器学习模型**:
  - 线性回归: LassoCV, RidgeCV
  - 支持向量机: SVR
  - 集成学习: RandomForestRegressor, StackingRegressor
  - Boosting 方法: XGBoost, LightGBM, CatBoost
- **模型选择与优化**: scikit-learn (cross validation, train/test split, scaling)

## 功能介绍

- 数据清洗与特征工程  
- 多种回归模型的训练与对比  
- 集成学习与模型堆叠（Stacking）  
- 预测结果可视化与误差分析  

## 项目亮点

- 综合运用了 **线性模型 + 集成学习 + Boosting** 方法，提升预测精度  
- 使用 **RobustScaler** 和 **交叉验证 (TimeSeriesSplit)** 提高模型泛化能力  
- 对比多模型性能，并通过 **Stacking Regressor** 进一步优化结果  
