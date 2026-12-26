.. _model_copilot_general:

======================
通用模型副驾驶
======================

**🤖 自动化模型研发副驾驶**
--------------------------------------------------------

📖 背景
~~~~~~~~~~~~~~
在快节奏的人工智能领域，每年发表的学术论文数量飞速增长。
这些论文引入的新模型、新技术与新方法能够显著推进最先进水平。
然而，复现和实现这些模型可能是一项艰巨的任务，需要大量的时间与专业知识。
研究者常常难以从论文中提取关键细节并将其转化为可运行的代码。
而这正是 **通用模型副驾驶** 的用武之地。

🎥 `演示 <https://rdagent.azurewebsites.net/report_model>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. raw:: html

    <div style="display: flex; justify-content: center; align-items: center;">
      <video width="600" controls>
        <source src="https://rdagent.azurewebsites.net/media/b35f904765b05099b0fcddbebe041a04f4d7bde239657e5fc24bf0cc.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

🌟 简介
~~~~~~~~~~~~~~~~
在该场景中，我们的自动化系统提出假设、构建模型、实现代码、执行回测，并利用反馈持续迭代。系统的目标是从 Qlib 库中自动优化性能指标，通过自主研究与发展找到最佳代码。

模型研发副驾驶场景
~~~~~~~~~~~~~~~~~~~~~~~~~~
**概览**

该演示自动从学术论文中提取模型并进行迭代开发，确保功能性与正确性。该场景通过阅读学术论文或其他资料，自动化 PyTorch 模型的开发。它支持多种数据类型，包括表格、时序与图数据。主工作流由两个核心组件构成：Reader（阅读器）与 Coder（编码器）。

**工作流组件**

1. **Reader（阅读器）**
   - 从学术论文或资料中解析并提取相关模型信息，包括架构、参数与实现细节。
   - 使用大语言模型把内容转换为结构化格式，供 Coder 使用。

2. **Evolving Coder（进化编码器）**
   - 将 Reader 的结构化信息转换为可执行的 PyTorch 代码。
   - 利用进化式编码机制确保张量形状正确，并用样本输入张量验证。
   - 迭代打磨代码，使其与原始资料描述一致。

**支持的数据类型**

- **表格数据**：具有行列的结构化数据，如电子表格或数据库。
- **时序数据**：按时间顺序索引的数据点序列，适用于预测与时序模式识别。
- **图数据**：以节点和边组织的数据，适用于网络分析与关系型任务。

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

  - 将论文（PDF 格式）上传到以下目录来准备相关文件，并把路径复制为 report_file_path。

    .. code-block:: sh

        rdagent/scenarios/general_model

  - 在同一虚拟环境中，于终端运行以下命令：

    .. code-block:: sh

        rdagent general_model --report-file-path=<path_to_pdf_file>
