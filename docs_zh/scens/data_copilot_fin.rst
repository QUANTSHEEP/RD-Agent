.. _data_copilot_fin:

=====================
金融数据副驾驶
=====================


**🤖 自动化量化交易与从研报中提取因子**
---------------------------------------------------------------------------------

📖 背景
~~~~~~~~~~~~~~
**研报** 是洞察的宝库，经常揭示能够驱动成功量化交易策略的潜在 **因子**。
然而，面对数量庞大的研报，高效地提取最有价值的洞察成为一项艰巨任务。

此外，与其仓促照搬研报中的因子，不如深入探究其构建的底层逻辑：
该因子是否捕捉了关键的市场动态？与你因子库中已有的因子相比有多大独特性？

因此，迫切需要一种系统化方法来设计一个能有效管理这一过程的框架。
而这正是 **金融数据副驾驶** 的用武之地。


🎥 `演示 <https://rdagent.azurewebsites.net/report_factor>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

    <div style="display: flex; justify-content: center; align-items: center;">
      <video width="600" controls>
        <source src="https://rdagent.azurewebsites.net/media/7b14b2bd3d8771da9cf7eb799b6d96729cec3d35c8d4f68060f3e2fd.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>


🌟 简介
~~~~~~~~~~~~~~~~
在该场景中，RDAgent 展示了从金融研报中提取因子、实现这些因子、并通过 Qlib 回测分析其表现的全过程。
这一过程会持续扩展并打磨因子库。

以下是更详细的步骤说明：

**第 1 步：假设生成 🔍**

- 基于金融研报的洞察，生成并提出初始假设，配以充分的推理与金融学论证。

**第 2 步：因子创建 ✨**

- 基于假设和金融研报拆分任务。
- 每个任务都涉及开发、定义并实现一个新的金融因子，包括其名称、描述、公式和变量。

**第 3 步：因子实现 👨‍💻**

- 根据描述实现因子代码，像开发者一样对其进行迭代演进。
- 对新建因子进行定量验证。

**第 4 步：用 Qlib 回测 📉**

- 将完整数据集接入因子实现代码并准备因子库。
- 在 Qlib 中使用 Alpha158 加新建因子和 LGBModel 进行回测，评估新因子的有效性与表现。

+----------------+------------+----------------+----------------------------------------------------+
| Dataset        | Model      | Factors        | Data Split                                         |
+================+============+================+====================================================+
| CSI300         | LGBModel   | Alpha158 Plus  | +-----------+--------------------------+           |
|                |            |                | | Train     | 2008-01-01 to 2014-12-31 |           |
|                |            |                | +-----------+--------------------------+           |
|                |            |                | | Valid     | 2015-01-01 to 2016-12-31 |           |
|                |            |                | +-----------+--------------------------+           |
|                |            |                | | Test      | 2017-01-01 to 2020-08-01 |           |
|                |            |                | +-----------+--------------------------+           |
+----------------+------------+----------------+----------------------------------------------------+

**第 5 步：反馈分析 🔍**

- 分析回测结果以评估表现。
- 吸收反馈以打磨假设并改进模型。

**第 6 步：假设修正 ♻️**

- 根据回测反馈修正假设。
- 重复该过程，持续改进模型。

⚡ 快速开始
~~~~~~~~~~~~~~~~~

请参阅 :doc:`../installation_and_configuration` 的安装部分来准备系统依赖。

运行以下命令即可体验我们的演示：

- 🐍 创建 Conda 环境

  - 创建一个 Python 新 conda 环境（3.10 和 3.11 在我们的 CI 中经过充分测试）：

    .. code-block:: sh

        conda create -n rdagent python=3.10

  - 激活环境：

    .. code-block:: sh

        conda activate rdagent

- 📦 安装 RDAgent

  - 你可以从 PyPI 安装 RDAgent 包：

    .. code-block:: sh

        pip install rdagent

- 🚀 运行应用

  - 下载你想提取因子的金融研报，存放到你喜欢的文件夹中。

  - 具体而言，你可以按下面的示例操作，或使用你自己的方法：

    .. code-block:: sh

        wget https://github.com/SunsetWolf/rdagent_resource/releases/download/reports/all_reports.zip
        unzip all_reports.zip -d git_ignore_folder/reports

  - 使用以下命令运行应用：

    .. code-block:: sh

        rdagent fin_factor_report --report-folder=git_ignore_folder/reports

  - 或者，你也可以把研报路径存入 `report_result_json_file_path`，格式如下：

    .. code-block:: json

        [
            "git_ignore_folder/report/fin_report1.pdf",
            "git_ignore_folder/report/fin_report2.pdf",
            "git_ignore_folder/report/fin_report3.pdf"
        ]

  - 然后使用以下命令运行应用：

    .. code-block:: sh

        rdagent fin_factor_report

🛠️ 模块配置
~~~~~~~~~~~~~~~~~~~~~

.. _Env Config:

- **Env Config（环境变量配置）**

可以在 `.env` 文件中设置以下环境变量来定制应用行为：

.. autopydantic_settings:: rdagent.app.qlib_rd_loop.conf.FactorFromReportPropSetting
    :settings-show-field-summary: False
    :show-inheritance:
    :exclude-members: Config

.. autopydantic_settings:: rdagent.components.coder.factor_coder.config.FactorCoSTEERSettings
    :settings-show-field-summary: False
    :members: coder_use_cache, data_folder, data_folder_debug, file_based_execution_timeout, select_method, max_loop, knowledge_base_path, new_knowledge_base_path
    :exclude-members: Config, python_bin, fail_task_trial_limit, v1_query_former_trace_limit, v1_query_similar_success_limit, v2_query_component_limit, v2_query_error_limit, v2_query_former_trace_limit, v2_error_summary, v2_knowledge_sampler
    :no-index:
