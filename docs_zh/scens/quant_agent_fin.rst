.. _quant_agent_fin:

=====================
金融量化智能体
=====================


**🥇首个数据中心化量化多智能体框架 RD-Agent(Q)**
---------------------------------------------------------------------

面向量化金融的 R&D-Agent，简称 **RD-Agent(Q)**，是首个数据中心化的多智能体框架，通过因子与模型的协同优化，自动完成量化策略的全栈研究与开发。

你可以通过 `论文 <https://arxiv.org/abs/2505.15155>`_ 了解 **RD-Agent(Q)** 的更多细节。

⚡ 快速开始
~~~~~~~~~~~~~~~~~

开始之前，请确保已正确安装 RD-Agent 并配置好环境。如果想了解如何安装与配置 RD-Agent，请参阅 `文档 <../installation_and_configuration.html>`_。

然后，运行以下命令即可启动框架：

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

        rdagent fin_quant


🛠️ 模块配置
~~~~~~~~~~~~~~~~~~~~~

.. _Env Config:

- **Env Config（环境变量配置）**

可以在 `.env` 文件中设置以下环境变量来定制应用行为：

.. autopydantic_settings:: rdagent.app.qlib_rd_loop.conf.QuantBasePropSetting
    :settings-show-field-summary: False
    :exclude-members: Config

.. autopydantic_settings:: rdagent.components.coder.factor_coder.config.FactorCoSTEERSettings
    :settings-show-field-summary: False
    :members: coder_use_cache, data_folder, data_folder_debug, file_based_execution_timeout, select_method, max_loop, knowledge_base_path, new_knowledge_base_path
    :exclude-members: Config, fail_task_trial_limit, v1_query_former_trace_limit, v1_query_similar_success_limit, v2_query_component_limit, v2_query_error_limit, v2_query_former_trace_limit, v2_error_summary, v2_knowledge_sampler
    :no-index:

- **Qlib 配置**
    - `model_template` 与 `factor_template` 两个目录中的 `.yaml` 文件包含在 Qlib 框架中运行相应模型或因子的一些配置。以下是其内容与作用的概览：
        - **通用配置**：
            - **provider_uri**：指定本地 Qlib 数据路径，设置为 `~/.qlib/qlib_data/cn_data`。
            - **market**：配置为 `csi300`，代表沪深 300 指数成分股。
            - **benchmark**：设置为 `SH000300`，用于回测评估。

        - **数据处理**：
            - **start_time** 与 **end_time**：定义完整的数据区间，从 `2008-01-01` 到 `2022-08-01`。
            - **fit_start_time**：模型拟合的起始日期，设置为 `2008-01-01`。
            - **fit_end_time**：模型拟合的结束日期，设置为 `2014-12-31`。
            - **特征与标签**：通过嵌套的数据加载器生成，组合了 `Alpha158DL`（生成 `RESI5`、`WVMA5`、`RSQR5`、`KLEN` 等工程化特征）和一个加载预计算因子文件（`combined_factors_df.parquet`）的 `StaticDataLoader`。
            - **标准化**：推理管线包含 `RobustZScoreNorm`（带截断）与 `Fillna`；训练管线包含 `DropnaLabel` 与 `CSZScoreNorm`。

        - **训练配置**：
            - **模型**：使用 `GeneralPTNN`，一个基于 PyTorch 的神经网络模型。
            - **数据集切分**：
                - **train**：`2008-01-01` 至 `2014-12-31`
                - **valid**：`2015-01-01` 至 `2016-12-31`
                - **test**：`2017-01-01` 至 `2020-08-01`

        - **默认超参数** （可通过命令行参数覆盖）：
            - **n_epochs**：`100`
            - **lr**：`2e-4`
            - **early_stop**：`10`
            - **batch_size**：`256`
            - **weight_decay**：`0.0`
            - **metric**：`loss`
            - **loss**：`mse`
            - **n_jobs**：`20`
            - **GPU**：`0` （如有可用 GPU 则使用 GPU 0）

        - **回测与评估**：
            - **策略**：`TopkDropoutStrategy`，选取前 50 只股票并随机剔除 5 只以引入探索。
            - **回测区间**：`2017-01-01` 至 `2020-08-01`
            - **初始资金**：`100,000,000`
            - **成本配置**：包含开仓/平仓成本、最低交易成本与滑点控制。

        - **记录与分析**：
            - **SignalRecord**：记录预测信号。
            - **SigAnaRecord**：执行信号分析（不分多空）。
            - **PortAnaRecord**：使用配置的策略与回测设置进行组合分析。
