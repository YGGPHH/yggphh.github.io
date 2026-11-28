---
title: See you at the beginning - 机器学习的过拟合现象
tags:
  - basics
  - deep-learning
  - machine-learning
---
# 什么是模型的过拟合？
无论是机器学习模型还是深度学习模型，其本质都是在训练数据集上对训练数据进行拟合，从而在学习的过程中修改模型内部的权重参数。模型经过训练之后，其内部的参数会被固定，并在验证集、测试集以及生产环境的数据流下运行推理。

假设