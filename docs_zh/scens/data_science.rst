.. _data_science_agent:

=======================
数据科学智能体
=======================

**🤖 自动化特征工程与模型调优进化**
------------------------------------------------------------------------------------------
数据科学智能体是一个能自动完成特征工程与模型调优的智能体。可用于解决各种数据科学问题，例如图像分类、时序预测与文本分类。

🌟 简介
~~~~~~~~~~~~~~~~~~

在该场景中，我们的自动化系统提出假设、选择动作、实现代码、执行验证，并利用反馈进行持续迭代。

目标是在验证集或 Kaggle 排行榜上自动优化性能指标，最终通过自主研究与发展发现最有效的特征与模型。

以下是更详细的步骤说明：

**第 1 步：假设生成 🔍**

- 基于先前实验分析和领域知识，生成并提出初始假设，配以充分的推理与金融学论证。

**第 2 步：实验创建 ✨**

- 将假设转化为任务。
- 在特征工程或模型调优中选择一个具体动作。
- 开发、定义并实现一个新特征或新模型，包括其名称、描述和公式。

**第 3 步：模型/特征实现 👨‍💻**

- 根据详细描述实现模型代码。
- 像开发者一样迭代演进模型，确保准确性与效率。

**第 4 步：在测试集或 Kaggle 上验证 📉**

- 使用测试集或 Kaggle 数据集验证新开发的模型。
- 基于验证结果评估模型的有效性与表现。

**第 5 步：反馈分析 🔍**

- 分析验证结果以评估表现。
- 用洞察打磨假设并增强模型。

**第 6 步：假设修正 ♻️**

- 根据验证反馈调整假设。
- 迭代该过程，持续改进模型。

📖 数据科学背景
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在不断发展的人工智能领域，**数据科学** 代表一种强大的范式：机器在医疗、金融、物流、科研等多种领域自主探索、检验假设并开发模型。

**数据科学** 智能体是这场变革的核心引擎，让用户可以自动化整个机器学习工作流：从假设生成到代码实现、验证与打磨——全部由性能反馈驱动。

借助 **数据科学** 智能体，研究者与开发者可以加速实验周期。无论是微调自定义模型，还是参加 Kaggle 这类高 stakes 基准竞赛，数据科学智能体都为智能化的自主发现打开了新边界。

🧭 示例指南——自定义数据集
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

🔧 **搭建 RD-Agent 环境**
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- 开始之前，请确保已正确安装 RD-Agent 并配置好环境。如果想了解如何安装与配置 RD-Agent，请参阅 `文档 <../installation_and_configuration.html>`_。

- 🔩 **在 .env 文件中设置环境变量**

  - 确定数据存放路径，并加入 ``.env`` 文件。

  .. code-block:: sh

    dotenv set DS_LOCAL_DATA_PATH <your local directory>/ds_data
    dotenv set DS_SCEN rdagent.scenarios.data_science.scen.DataScienceScen

📥 **准备自定义数据集**
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  - 数据科学竞赛数据集通常由两部分组成：``competition dataset`` （竞赛数据集）与 ``evaluation dataset`` （评估数据集）。（我们提供了一个名为 `arf-12-hours-prediction-task` 的自定义数据集 `样例 <https://github.com/microsoft/RD-Agent/tree/main/rdagent/scenarios/data_science/example>`_ 供参考。）

    - ``competition dataset`` 包含 **训练数据**、**测试数据**、**描述文件**、**格式化提交文件**、**数据采样代码**。

    - ``evaluation dataset`` 包含 **标准答案文件**、**数据检查代码** 与 **得分计算代码**。

  - 我们以 ``arf-12-hours-prediction-task`` 数据为样例介绍竞赛数据集的准备流程。

    - 创建 ``ds_data/source_data/arf-12-hours-prediction-task`` 文件夹，用于存放原始数据集。

      - 竞赛 ``arf-12-hours-prediction-task`` 的原始文件有两个：``ARF_12h.csv`` 与 ``X.npz``。

    - 创建 ``ds_data/source_data/arf-12-hours-prediction-task/prepare.py``，把原始数据切分为 **训练数据**、**测试数据**、**格式化提交文件** 与 **标准答案文件**。（你需要根据自己的原始数据编写脚本。）

      - 下面展示 ``arf-12-hours-prediction-task`` 原始数据的预处理代码。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/source_data/arf-12-hours-prediction-task/prepare.py
        :language: python
        :caption: ds_data/source_data/arf-12-hours-prediction-task/prepare.py
        :linenos:

      - 程序执行结束时，``ds_data`` 文件夹的结构如下：

      .. code-block:: text

        ds_data
        ├── arf-12-hours-prediction-task
        │   ├── train
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   ├── test
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   └── sample_submission.csv
        ├── eval
        │   └── arf-12-hours-prediction-task
        │       └── submission_test.csv
        └── source_data
            └── arf-12-hours-prediction-task
                ├── ARF_12h.csv
                ├── prepare.py
                └── X.npz

    - 创建 ``ds_data/arf-12-hours-prediction-task/description.md``，描述比赛、目标、数据集等信息。

      - 下面展示 ``arf-12-hours-prediction-task`` 的描述文件

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/arf-12-hours-prediction-task/description.md
        :language: markdown
        :caption: ds_data/arf-12-hours-prediction-task/description.md
        :linenos:

    - 创建 ``ds_data/arf-12-hours-prediction-task/sample.py``，用于构建调试用的采样数据。

      - 下面展示基于 ``arf-12-hours-prediction-task`` 数据集构建调试采样数据的脚本。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/arf-12-hours-prediction-task/sample.py
        :language: markdown
        :caption: ds_data/arf-12-hours-prediction-task/sample.py
        :linenos:

    - 创建 ``ds_data/eval/arf-12-hours-prediction-task/valid.py``，用于检查提交文件的合法性，确保其格式与参考文件一致。

      - 下面展示基于 ``arf-12-hours-prediction-task`` 数据检查提交合法性的脚本。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/eval/arf-12-hours-prediction-task/valid.py
        :language: markdown
        :caption: ds_data/eval/arf-12-hours-prediction-task/valid.py
        :linenos:

    - 创建 ``ds_data/eval/arf-12-hours-prediction-task/grade.py``，基于提交文件与 **标准答案文件** 计算得分，并以 JSON 格式输出结果。

      - 下面展示基于 ``arf-12-hours-prediction-task`` 数据实现的打分脚本。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/eval/arf-12-hours-prediction-task/grade.py
        :language: markdown
        :caption: ds_data/eval/arf-12-hours-prediction-task/grade.py
        :linenos:

  - 至此，你已创建完整的数据集。正确的数据集结构应如下所示。

    .. code-block:: text

        ds_data
        ├── arf-12-hours-prediction-task
        │   ├── train
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   ├── test
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   ├── description.md
        │   ├── sample_submission.csv
        │   └── sample.py
        ├── eval
        │   └── arf-12-hours-prediction-task
        │       ├── grade.py
        │       ├── submission_test.csv
        │       └── valid.py
        └── source_data
            └── arf-12-hours-prediction-task
                ├── ARF_12h.csv
                ├── prepare.py
                └── X.npz

  - 以上展示了完整的数据集创建流程，其中部分文件并非必需，实践中你可以按需自定义数据集。

    - 如果不需要测试集得分，可以不在 prepare 代码中生成 **格式化提交文件** 与 **标准答案文件**，也无需编写 **数据检查代码** 与 **得分计算代码**。

    - **数据采样代码** 也可按实际需要创建；如果不提供 **数据采样代码**，RD-Agent 会在运行时交给 LLM 采样。

      - 在默认采样方式（``create_debug_data``）中，默认采样比例（参数 ``min_frac``）为 1%；如果 1% 的数据少于 5 条，则采样 5 条（参数 ``min_num``）。可以通过这两个参数调整采样比例。

        - 如果你有自定义的数据采样代码，需要在运行前在 ``.env`` 文件中把 ``DS_SAMPLE_DATA_BY_LLM`` 设为 ``False`` （默认为 True），程序运行时才会使用你的自定义采样代码。在命令行执行这行命令即可：

          .. code-block:: sh

            dotenv set DS_SAMPLE_DATA_BY_LLM False

        - 此外，我们在 `rdagent.scenarios.data_science.debug.data.create_debug_data <https://github.com/microsoft/RD-Agent/blob/main/rdagent/scenarios/data_science/debug/data.py#L605>`_ 提供了一种数据采样方法。该方法默认采样比例（参数 ``min_frac``）为 1%；如果 1% 的数据少于 5 条，则采样 5 条（参数 ``min_num``）。可以通过以下两种方式使用。

          - 你可以在 ``.env`` 文件中把 ``DS_SAMPLE_DATA_BY_LLM`` 设为 ``False``，程序运行时会使用 RD-Agent 提供的采样代码。

            .. code-block:: sh

              dotenv set DS_SAMPLE_DATA_BY_LLM False

          - 如果你认为 RD-Agent 提供的采样方法的参数不合适，可以在以下命令中自定义参数并运行，同时在 ``.env`` 中把 ``DS_SAMPLE_DATA_BY_LLM`` 设为 ``False``，程序运行时会使用你提供的采样数据。

            .. code-block:: sh

              python rdagent/app/data_science/debug.py --dataset_path <dataset path> --competition <competiton_name> --min_frac <sampling ratio> --min_num <minimum number of sampling>
              dotenv set DS_SAMPLE_DATA_BY_LLM False

  - 如果你不需要测试集得分、并把数据采样交给 LLM，或者使用 RD-Agent 提供的采样方法，只需准备最小数据集。最简数据集的结构如下所示。

    .. code-block:: text

        ds_data
        ├── arf-12-hours-prediction-task
        │   ├── train
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   ├── test
        │   │   ├── ARF_12h.csv
        │   │   └── X.npz
        │   └── description.md
        └── source_data
            └── arf-12-hours-prediction-task
                ├── ARF_12h.csv
                ├── prepare.py
                └── X.npz

  - 我们按上述描述准备了一个数据集供参考，可用以下命令下载。

    .. code-block:: sh

      wget https://github.com/SunsetWolf/rdagent_resource/releases/download/ds_data/arf-12-hours-prediction-task.zip

⚙️ **为自定义数据集配置环境**
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  .. code-block:: sh

      dotenv set DS_SCEN rdagent.scenarios.data_science.scen.DataScienceScen
      dotenv set DS_LOCAL_DATA_PATH <your local directory>/ds_data
      dotenv set DS_CODER_ON_WHOLE_PIPELINE True

  - 📘 更多环境变量（可选）

    - 如果想查看所有可用环境变量，可以参考数据科学场景的配置文件：

    .. literalinclude:: ../../rdagent/app/data_science/conf.py
      :language: python
      :linenos:

    - 这些变量让你在数据科学场景中拥有更细粒度的控制。

🚀 **运行应用**
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

  - 🌏 直接使用以下命令即可运行应用：

    .. code-block:: sh

        rdagent data_science --competition <Competition ID>

    - 以下展示基于 ``arf-12-hours-prediction-task`` 数据的运行命令

      .. code-block:: sh

          rdagent data_science --competition arf-12-hours-prediction-task

    -  `rdagent data_science` 命令的更多 CLI 参数：

      .. automodule:: rdagent.app.data_science.loop
        :members:
        :no-index:

  - 📈 可视化 R&D 过程

    - 我们提供了 Web UI 来可视化日志。只需运行：

      .. code-block:: sh

          rdagent ui --port <custom port> --log-dir <your log folder like "log/"> --data_science True

    - 然后输入日志路径即可可视化 R&D 过程。

  - 🧪 给测试结果打分

    - 最后，关闭程序，用以下命令获取测试集得分。

    .. code-block:: sh

      dotenv run -- python rdagent/log/mle_summary.py grade <url_to_log>

    这里 <url_to_log> 指运行过程中生成的日志文件夹的上级目录。

🕹️ Kaggle 智能体
~~~~~~~~~~~~~~~~

📖 背景
^^^^^^^^^^^^^^

在数据科学竞赛的舞台上，Kaggle 是终极竞技场：数据爱好者在这里运用算法的力量应对真实世界的挑战。
Kaggle 智能体是一件关键工具，帮助参赛者无缝整合最先进的模型与数据集，把原始数据转化为可操作的洞察。

利用 **Kaggle 智能体**，数据科学家可以打造创新方案，不仅挖掘隐藏模式，还能显著提升预测精度与模型稳健性。

🧭 示例指南——Kaggle 数据集
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

🛠️ 赛前准备
""""""""""""""""""""""""""""""""""

- 🔨 **配置 Kaggle API**

  - 在 `Kaggle <https://www.kaggle.com/>`_ 网站注册并登录。
  - 点击头像（通常在页面右上角）-> ``Settings`` -> ``Create New Token``，会下载一个名为 ``kaggle.json`` 的文件。
  - 把 ``kaggle.json`` 移到 ``~/.config/kaggle/``
  - 修改 ``kaggle.json`` 文件权限。

    .. code-block:: sh

      chmod 600 ~/.config/kaggle/kaggle.json

  - 关于 Kaggle API 设置的更多信息，参阅 `Kaggle API <https://github.com/Kaggle/kaggle-api>`_。

- 🔩 **在 .env 文件中设置环境变量**

  - 确定数据存放路径，并加入 ``.env`` 文件。

  .. code-block:: sh

    mkdir -p <your local directory>/ds_data
    dotenv set KG_LOCAL_DATA_PATH <your local directory>/ds_data

  - 📘 更多环境变量（可选）

    - 如果想查看所有可用环境变量，可以参考数据科学场景的配置文件：

    .. literalinclude:: ../../rdagent/app/data_science/conf.py
      :language: python
      :linenos:

    - 这些变量让你在数据科学场景中拥有更细粒度的控制。

- 🗳️ **加入比赛**

  - 如果你的 Kaggle API 账号尚未加入某个比赛，需要在运行程序前先加入比赛。

    - 在比赛详情页底部可以找到 ``Join the competition`` 按钮，点击并选择 ``I Understand and Accept`` 即可加入。

    - 在下方的 **Competition List Available** 中可以跳转到比赛详情页。

📥 准备比赛数据并配置 RD-Agent 环境
""""""""""""""""""""""""""""""""""""""

- 作为数据科学的子集，Kaggle 数据集仍遵循数据科学的格式。据此，Kaggle 数据集按是否受 **MLE-Bench** 支持分为两类。

  - 什么是 **MLE-Bench**？

    - **MLE-Bench** 是一个综合基准，用真实场景评估 AI 系统的 **机器学习工程** 能力。数据集包含多个 Kaggle 比赛。由于 Kaggle 不为这些比赛提供预留测试集，该基准附带了把公开训练数据切分为新训练集与测试集的准备脚本，以及每个比赛的打分脚本以准确评估提交得分。

  - 我要跑的比赛是否受 **MLE-Bench** 支持？

    - 所有 **MLE-Bench** 支持的比赛见 `这里 <https://github.com/openai/mle-bench/tree/main/mlebench/competitions>`_。

- 为 **MLE-Bench** 支持的比赛准备数据。

  - 如果你认可 **MLE-Bench** 的标准，那么无需自己准备数据集，只需配置 ``.env`` 文件即可自动下载。

    - 配置环境变量：添加 ``DS_IF_USING_MLE_DATA`` 并设为 ``True``。

      .. code-block:: sh

        dotenv set DS_IF_USING_MLE_DATA True

    - 配置环境变量：添加 ``DS_SAMPLE_DATA_BY_LLM`` 并设为 ``True``。

      .. code-block:: sh

        dotenv set DS_SAMPLE_DATA_BY_LLM True

    - 配置环境变量：添加 ``DS_SCEN`` 并设为 ``rdagent.scenarios.data_science.scen.KaggleScen``。

      .. code-block:: sh

        dotenv set DS_SCEN rdagent.scenarios.data_science.scen.KaggleScen

  - 至此即可开始运行比赛，数据会自动下载，LLM 会自动提取最小数据集。

    - 运行程序后 ds_data 文件夹的结构如下（以 ``tabular-playground-series-dec-2021`` 比赛为例）。

      .. code-block:: text

        ds_data
        ├── tabular-playground-series-dec-2021
        │   ├── description.md
        │   ├── sample_submission.csv
        │   ├── test.csv
        │   └── train.csv
        └── zip_files
            └── tabular-playground-series-dec-2021
                └── tabular-playground-series-dec-2021.zip

      - ``ds_data/zip_files`` 文件夹存放从 Kaggle 网站下载的比赛原始数据 zip 文件。

  - 运行时，RD-Agent 会自动构建 `rdagent/scenarios/kaggle/docker/mle_bench_docker/Dockerfile <https://github.com/microsoft/RD-Agent/blob/main/rdagent/scenarios/kaggle/docker/mle_bench_docker/Dockerfile>`_ 指定的 Docker 镜像。该镜像负责下载 MLE-Bench 所需的数据集与打分文件。

  注意：首次运行可能比后续运行耗时更久，因为首次需要下载并配置 Docker 镜像和数据。

- 为 **MLE-Bench** 不支持的比赛准备数据。

  - 作为数据科学的子集，我们可以按照数据科学数据集的格式和步骤准备 Kaggle 数据集。下面以比赛 ``playground-series-s4e9`` 为例介绍 Kaggle 数据集的准备流程。

    - 创建 ``ds_data/source_data/playground-series-s4e9`` 文件夹，用于存放原始数据集。

      - 比赛 ``playground-series-s4e9`` 的原始文件有：``train.csv``、``test.csv``、``sample_submission.csv``，获取原始数据有两种方式：

        - 在 `Kaggle 官网 <https://www.kaggle.com/competitions/playground-series-s4e9/data>`_ 找到比赛所需的原始数据。

        - 或使用命令行下载比赛原始数据，下载命令如下。

          .. code-block:: sh

            kaggle competitions download -c playground-series-s4e9

    - 创建 ``ds_data/source_data/playground-series-s4e9/prepare.py``，把原始数据切分为 **训练数据**、**测试数据**、**格式化提交文件** 与 **标准答案文件**。（你需要根据自己的原始数据编写脚本。）

      - 下面展示 ``playground-series-s4e9`` 原始数据的预处理代码。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/source_data/playground-series-s4e9/prepare.py
        :language: python
        :caption: ds_data/source_data/playground-series-s4e9/prepare.py
        :linenos:

      - 程序执行结束时，``ds_data`` 文件夹的结构如下：

      .. code-block:: text

        ds_data
        ├── playground-series-s4e9
        │   ├── train.csv
        │   ├── test.csv
        │   └── sample_submission.csv
        ├── eval
        │   └── playground-series-s4e9
        │       └── submission_test.csv
        └── source_data
            └── playground-series-s4e9
                ├── prepare.py
                ├── sample_submission.csv
                ├── test.csv
                └── train.csv

    - 创建 ``ds_data/playground-series-s4e9/description.md``，描述比赛、数据集说明等信息。比赛描述信息与数据集描述信息可分别从 Kaggle 网站的 `比赛说明页 <https://www.kaggle.com/competitions/playground-series-s4e9/overview>`_ 和 `数据说明页 <https://www.kaggle.com/competitions/playground-series-s4e9/data>`_ 获取。

      - 下面展示 ``playground-series-s4e9`` 的描述文件

        .. literalinclude:: ../../rdagent/scenarios/data_science/example/playground-series-s4e9/description.md
          :language: markdown
          :caption: ds_data/playground-series-s4e9/description.md
          :linenos:

    - 创建 ``ds_data/eval/playground-series-s4e9/valid.py``，用于检查提交文件的合法性，确保其格式与参考文件一致。

      - 下面展示基于 ``playground-series-s4e9`` 数据检查提交合法性的脚本。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/eval/playground-series-s4e9/valid.py
        :language: markdown
        :caption: ds_data/eval/playground-series-s4e9/valid.py
        :linenos:

    - 创建 ``ds_data/eval/playground-series-s4e9/grade.py``，基于提交文件与 **标准答案文件** 计算得分，并以 JSON 格式输出结果。

      - 下面展示基于 ``playground-series-s4e9`` 数据实现的打分脚本。

      .. literalinclude:: ../../rdagent/scenarios/data_science/example/eval/playground-series-s4e9/grade.py
        :language: markdown
        :caption: ds_data/eval/playground-series-s4e9/grade.py
        :linenos:

  - 本例中我们没有创建 ``ds_data/eval/playground-series-s4e9/sample.py``，默认使用 RD-Agent 提供的采样方法。

  - 至此，你已创建完整的数据集。正确的数据集结构应如下所示。

    .. code-block:: text

        ds_data
        ├── playground-series-s4e9
        │   ├── train.csv
        │   ├── test.csv
        │   ├── description.md
        │   └── sample_submission.csv
        ├── eval
        │   └── playground-series-s4e9
        │       ├── grade.py
        │       ├── submission_test.csv
        │       └── valid.py
        └── source_data
            └── playground-series-s4e9
                ├── prepare.py
                ├── sample_submission.csv
                ├── test.csv
                └── train.csv

  - 我们按上述描述准备了一个数据集供参考，可用以下命令下载。

    .. code-block:: sh

      wget https://github.com/SunsetWolf/rdagent_resource/releases/download/ds_data/playground-series-s4e9.zip

  - 接下来，为 ``playground-series-s4e9`` 比赛配置环境。可以在命令行执行以下命令完成。

    .. code-block:: sh

      dotenv set DS_IF_USING_MLE_DATA False
      dotenv set DS_SAMPLE_DATA_BY_LLM False
      dotenv set DS_SCEN rdagent.scenarios.data_science.scen.KaggleScen

🚀 **运行应用**
""""""""""""""""""""""""""""""""""""

  - 🌏 直接使用以下命令即可运行应用：

    .. code-block:: sh

        rdagent data_science --competition <Competition ID>

    - 以下展示基于 ``playground-series-s4e9`` 数据的运行命令

      .. code-block:: sh

          rdagent data_science --competition playground-series-s4e9

    -  `rdagent data_science` 命令的更多 CLI 参数：

      .. automodule:: rdagent.app.data_science.loop
        :members:
        :no-index:

  - 📈 可视化 R&D 过程

    - 我们提供了 Web UI 来可视化日志。只需运行：

      .. code-block:: sh

          rdagent ui --port <custom port> --log-dir <your log folder like "log/"> --data_science True

    - 然后输入日志路径即可可视化 R&D 过程。

  - 🧪 给测试结果打分

    - 最后，关闭程序，用以下命令获取测试集得分。

    .. code-block:: sh

      dotenv run -- python rdagent/log/mle_summary.py grade <url_to_log>

    - 如果你在 ``ds_data/eval/playground-series-s4e9/grade.py`` 配置了完整输出，或所跑比赛受 **MLE-Bench** 支持，也可以运行以下命令汇总得分。

    .. code-block:: sh

      rdagent grade_summary --log-folder=<url_to_log>

    这里 <url_to_log> 指运行过程中生成的日志文件夹的上级目录。
