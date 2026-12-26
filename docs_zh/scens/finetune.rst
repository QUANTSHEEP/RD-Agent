.. _finetune_agent:

================================
FT-Agent：LLM 微调
================================

FT-Agent 是 RD-Agent 的自主 LLM 微调场景，由 ICML 2026 论文
`FT-Dojo: Towards Autonomous LLM Fine-Tuning with Language
Agents <https://arxiv.org/abs/2603.01712>`_ 提出。

该场景自动化了基准驱动的数据处理、LLaMA-Factory 训练配置、快速失败校验、
OpenCompass 评估以及基于反馈的迭代。

完整用户指南维护在仓库中：

`rdagent/app/finetune/llm/README.md <https://github.com/microsoft/RD-Agent/blob/main/rdagent/app/finetune/llm/README.md>`_

配置好所需的 ``FT_*`` 设置后，最小运行命令为：

.. code-block:: sh

   rdagent llm_finetune --base-model Qwen/Qwen2.5-7B-Instruct

运行该场景前请务必阅读完整指南。首次运行可能下载大型数据集/模型资源，
并消耗大量 LLM API 调用与 GPU 时长。
