=========
场景
=========

场景列表
=========

在数据驱动场景的两个关键领域——模型实现与数据构建——中，我们的系统旨在扮演两种角色：🦾copilot（副驾驶）与 🤖agent（智能体）。

- 🦾copilot 遵循人类指令，自动化重复性任务。
- 🤖agent 更具自主性，主动提出想法以在未来获得更好的结果。

支持的场景如下：


.. list-table::
    :header-rows: 1

    * - 场景/目标
      - 模型实现
      - 数据构建
    * - 💹 金融
      - :ref:`🥇首个数据中心化量化多智能体框架 <quant_agent_fin>`
      - :ref:`🤖迭代式想法提出与进化 <model_agent_fin>`

        :ref:`🦾自动研报阅读与实现 <data_copilot_fin>`

        :ref:`🤖迭代式想法提出与进化 <data_agent_fin>`
    * - 🏭 通用
      - :ref:`🦾自动论文阅读与实现 <model_copilot_general>`

        :ref:`🧪FT-Agent LLM 微调 <finetune_agent>`
      - :ref:`🤖 数据科学 <data_science_agent>`


.. toctree::
    :maxdepth: 1
    :caption: Doctree:
    :hidden:

    quant_agent_fin
    data_agent_fin
    data_copilot_fin
    model_agent_fin
    model_copilot_general
    data_science
    finetune
