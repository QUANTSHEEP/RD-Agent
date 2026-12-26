==============================
基准测试
==============================

简介
=============

对 R&D 能力进行基准评测是该领域的关键研究问题。我们正在持续探索评测这些能力的方法，当前的基准测试列在本页中。

开发能力基准评测
===================================

基准评测用于在固定数据下评估因子的有效性，主要包括以下步骤：

1. :ref:`读取并准备 eval_data <data>`

2. :ref:`声明待测试的方法并传入参数 <config>`

3. :ref:`声明评测方法并传入参数 <config>`

4. :ref:`运行评测 <run>`

5. :ref:`保存并展示结果 <show>`

配置
-------------
.. _config:

.. autopydantic_settings:: rdagent.components.benchmark.conf.BenchmarkSettings

示例
+++++++
.. _example:

``bench_test_round`` 的默认值是 10，运行约需 2 小时。要把 ``10`` 改成 ``2``，在 .env 文件中按下例所示调整环境变量。

.. code-block:: Properties

      BENCHMARK_BENCH_TEST_ROUND=2

数据格式
-------------
.. _data:

``bench_data_path`` 中的样本数据是一个字典，每个键代表一个因子名称。每个键对应的值是包含以下信息的因子数据：

- **description**：因子的文字描述。
- **formulation**：表示因子公式的 LaTeX 公式。
- **variables**：因子涉及的变量字典。
- **Category**：因子的类别或分类。
- **Difficulty**：实现或理解该因子的难度。
- **gt_code**：与因子关联的一段代码。

数据格式示例如下：

.. literalinclude:: ../../rdagent/components/benchmark/example.json
   :language: json

请确保数据放置在 ``FACTOR_COSTEER_SETTINGS.data_folder_debug`` 中。数据文件应为 ``.h5`` 或 ``.md`` 格式，且不能存放在任何子文件夹中。LLM 智能体会审阅文件内容并实现任务。

.. TODO: Add a script to automatically generate the data in the `rdagent/app/quant_factor_benchmark/data` folder.

运行基准测试
-------------
.. _run:

完成 :doc:`../installation_and_configuration` 后即可启动基准测试。

.. code-block:: Properties

      dotenv run -- python rdagent/app/benchmark/factor/eval.py

完成后会生成一个 pkl 文件，其路径会打印在控制台的最后一行。

展示结果
-------------
.. _show:

``analysis.py`` 脚本读取 pkl 文件并转换为图片。修改 ``rdagent/app/quant_factor_benchmark/analysis.py`` 中的 Python 代码，指定 pkl 文件路径和 png 文件的输出路径。

.. code-block:: Properties

      dotenv run -- python rdagent/app/benchmark/factor/analysis.py <log/path to.pkl>

png 文件会保存到指定路径，如下所示。

.. image:: ../_static/benchmark.png

相关论文
-------------

- `Towards Data-Centric Automatic R&D <https://arxiv.org/abs/2404.11276>`_：
  我们开发了一个名为 RD2Bench 的综合基准，用于评估数据与模型的 R&D 能力。该基准包含一系列描述特征或模型结构的任务，用于评估 LLM 智能体实现它们的能力。

.. code-block:: bibtex

    @misc{chen2024datacentric,
        title={Towards Data-Centric Automatic R&D},
        author={Haotian Chen and Xinjie Shen and Zeqi Ye and Wenjun Feng and Haoxue Wang and Xiao Yang and Xu Yang and Weiqing Liu and Jiang Bian},
        year={2024},
        eprint={2404.11276},
        archivePrefix={arXiv},
        primaryClass={cs.AI}
    }

.. image:: https://github.com/user-attachments/assets/494f55d3-de9e-4e73-ba3d-a787e8f9e841

要复现论文中的基准测试，请参考以下文件中列出的因子：`RD2bench.json <../_static/RD2bench.json>`_。
评测结果时请注意使用 ``only_correct_format=False``。
