.. _data_agent_fin:

=====================
金融数据智能体
=====================


**🤖 自动化量化交易与迭代式因子进化**
-------------------------------------------------------------------

📖 背景
~~~~~~~~~~~~~~
在瞬息万变的量化交易世界中，**因子** 是交易者用来利用市场无效性的战略工具。
这些因子——从市盈率这类简单指标，到现金流贴现这类复杂模型——是高精度预测股价的关键。

借助这些因子，量化交易者可以构建精细的策略，既能识别市场模式，又能显著提升交易效率与精度。
系统性地分析并应用这些因子的能力，正是普通交易与真正的策略性市场博弈之间的分水岭。
而这正是 **金融数据智能体** 的用武之地。

🎥 `演示 <https://rdagent.azurewebsites.net/factor_loop>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

    <div style="display: flex; justify-content: center; align-items: center;">
      <video width="600" controls>
        <source src="https://rdagent.azurewebsites.net/media/65bb598f1372c1857ccbf09b2acf5d55830911625048c03102291098.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>


🌟 简介
~~~~~~~~~~~~~~~~
在该场景中，我们的智能体展示了假设生成、知识构建与决策制定的迭代过程。

它展示了金融因子如何通过持续的反馈与打磨不断进化。

以下是更详细的步骤说明：

**第 1 步：假设生成 🔍**

- 基于先前实验分析和领域知识，生成并提出初始假设，配以充分的推理与金融学论证。

**第 2 步：因子创建 ✨**

- 基于假设拆分任务。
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

  - 直接运行以下命令即可启动应用：

    .. code-block:: sh

        rdagent fin_factor


🛠️ 模块配置
~~~~~~~~~~~~~~~~~~~~~

.. _Env Config:

- **Env Config（环境变量配置）**

可以在 `.env` 文件中设置以下环境变量来定制应用行为：

.. autopydantic_settings:: rdagent.app.qlib_rd_loop.conf.FactorBasePropSetting
    :settings-show-field-summary: False
    :exclude-members: Config

.. autopydantic_settings:: rdagent.components.coder.factor_coder.config.FactorCoSTEERSettings
    :settings-show-field-summary: False
    :members: coder_use_cache, data_folder, data_folder_debug, file_based_execution_timeout, select_method, max_loop, knowledge_base_path, new_knowledge_base_path
    :exclude-members: Config, fail_task_trial_limit, v1_query_former_trace_limit, v1_query_similar_success_limit, v2_query_component_limit, v2_query_error_limit, v2_query_former_trace_limit, v2_error_summary, v2_knowledge_sampler
    :no-index:
