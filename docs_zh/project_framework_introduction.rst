===============================
框架设计与组件
===============================

框架与组件
=========================

.. NOTE: This depends on the correctness of `c-v` of github.

.. image:: _static/Framework-RDAgent.png
    :alt: Components & Feature Level

上图展示了 RDAgent 的整体框架。

在数据挖掘专家的日常研发工作中，他们会提出一个假设（例如：RNN 这样的模型结构能够捕捉时序数据中的模式），设计实验（例如：金融数据包含时序特性，可以在该场景中验证这一假设），把实验实现为代码（例如：PyTorch 模型结构），然后执行代码获得反馈（例如：指标、loss 曲线等）。专家从反馈中学习，并在下一轮迭代中改进。

我们建立了一套基础的方法框架，能够持续地提出假设、验证假设，并从真实世界获取反馈。这是首个支持与真实世界验证相衔接的科学研究自动化框架。


.. image:: https://github.com/user-attachments/assets/60cc2712-c32a-4492-a137-8aec59cdc66e
    :alt: Class Level Figure

上图展示了主要的类，以及它们如何嵌入整个工作流，适合想深入了解代码细节的读者。


.. Detailed Design
.. ===============
