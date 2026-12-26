=========================
开发指南
=========================

如果你想尝试最新版本或为 RD-Agent 做贡献，可以从源码安装并按照本页的命令操作。

   .. code-block:: bash

      git clone https://github.com/microsoft/RD-Agent


🔧准备开发环境
=========================

- 搭建开发环境。

   .. code-block:: bash

      make dev

- 运行 lint 与检查。

   .. code-block:: bash

      make lint


- 部分 lint 问题可以自动修复。我们在 Makefile 中加了便捷命令。

   .. code-block:: bash

      make auto-lint



代码结构
=========================

.. code-block:: text

    📂 src
    ➥ 📂 <project name>: avoid namespace conflict
      ➥ 📁 core
      ➥ 📁 components/A
      ➥ 📁 components/B
      ➥ 📁 components/C
      ➥ 📁 scenarios/X
      ➥ 📁 scenarios/Y
      ➥ 📂 app
    ➥ 📁 scripts

.. list-table::
   :header-rows: 1

   * - 目录名
     - 说明
   * - 📁 core
     - 系统的核心框架。所有类都应是抽象的，通常不能直接使用。
   * - 📁 component/A
     - 可被其他部分（例如场景）复用的组件。core 类的许多子类位于这里。
   * - 📁 scenarios/X
     - 面向特定场景的具体功能（通常基于 components 或 core 构建）。这些模块往往不能跨场景复用。
   * - 📁 app
     - 面向特定场景的应用（通常基于 components 或 scenarios 构建）。删除其中任何一个都不影响系统完整性或其他场景。
   * - 📁 scripts
     - 快速粗糙的脚本。它们是 core、components、scenarios 与 apps 的候选来源。



约定
===========


文件命名约定
----------------------

.. list-table::
   :header-rows: 1

   * - 名称
     - 说明
   * - `conf.py`
     - 模块、应用与项目的配置。

.. <!-- TODO: renaming files -->


生成代码与制品的安全边界
====================================================

RD-Agent 会执行生成的代码，并处理外部工具产生的文件。即使整个工作流由可信的操作者启动，
也应把文件名、压缩包成员、子进程输出、比赛名称与环境名称视为不可信输入。

Workspace 文件操作
-------------------------

对实验 workspace 拥有的文件，请使用 :meth:`FBWorkspace.inject_files <rdagent.core.experiment.FBWorkspace.inject_files>`
与 :meth:`FBWorkspace.remove_files <rdagent.core.experiment.FBWorkspace.remove_files>`。
这些方法只接受 ``workspace_path`` 内部的相对路径。父目录穿越、绝对路径以及通过符号链接逃逸的路径
都会在写入或删除前被拒绝。

不要根据生成的文件名构造未校验的路径，然后直接调用 ``write_text()``、``unlink()`` 或其他文件系统操作。
新的 workspace API 应对每个写入与删除分支应用同样的“解析后路径必须包含在 workspace 内”规则。

压缩包解压
------------------

对可能包含外部提供条目的压缩包，请使用 ``rdagent.utils.archive.safe_extract_zip`` 与
``rdagent.utils.archive.safe_extract_tar``。这些辅助函数会拒绝：

* 绝对路径与父目录穿越的成员路径；
* 符号链接与硬链接；
* 设备节点及其他特殊文件类型；以及
* 默认成员数超过 10,000 的压缩包。

在这些路径上避免使用 ``ZipFile.extractall()`` 与 ``TarFile.extractall()``。如果某个工作流确实需要链接、
特殊文件或更大的压缩包，请在单独评审的可信数据路径中处理该输入，而不是削弱共享辅助函数。

命令与解析的进程输出
----------------------------------

只要任何参数是可变的，就以列表形式传参并使用 ``shell=False``。Conda 环境名仅允许字母、数字、``_``、``-``
与 ``.``，Python 版本必须是数字点分版本。Kaggle 比赛标识符使用相应的比赛 slug 校验器。

绝不要用 ``eval()`` 解析子进程或容器输出。得分输出必须是有限的数值 JSON。旧版形如 Python 字典的训练指标，
仅在无法使用 JSON 时才可用 ``ast.literal_eval()`` 解析。
