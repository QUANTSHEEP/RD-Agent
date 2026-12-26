==============================
安装与配置
==============================

安装
============

**安装 RDAgent**：针对不同场景

- 纯用户：请使用 ``pip install rdagent`` 安装 RDAgent
- 开发者：`参见开发文档 <development.html>`_

**安装 Docker**：RDAgent 为研发而设计，像人类研究员和开发者一样工作。它能在多种环境中编写并运行代码，主要使用 Docker 执行代码，这让其余依赖保持简单。在尝试大多数场景之前，用户必须确保已安装 Docker。安装说明请参阅 `官方 🐳Docker 页面 <https://docs.docker.com/engine/install/>`_。
请确保当前用户可以 **不使用 sudo** 运行 Docker 命令。可以用 `docker run hello-world` 验证。

LiteLLM 后端配置（默认）
=======================================

.. note::
   🔥 **注意**：我们现在提供对 **DeepSeek** 模型的实验性支持！你可以使用 DeepSeek 官方 API 获得高性价比、高性能的推理。DeepSeek 的配置示例见下文。

方案 1：两个模型共用统一 API base
------------------------------------------

   .. code-block:: Properties

      # Set to any model supported by LiteLLM.
      CHAT_MODEL=gpt-4o
      EMBEDDING_MODEL=text-embedding-3-small
      # Configure unified API base
      # The backend api_key fully follows the convention of litellm.
      OPENAI_API_BASE=<your_unified_api_base>
      OPENAI_API_KEY=<replace_with_your_openai_api_key>

方案 2：Chat 与 Embedding 模型分别使用不同 API base
----------------------------------------------------------

   .. code-block:: Properties

      # Set to any model supported by LiteLLM.

      # CHAT MODEL:
      CHAT_MODEL=gpt-4o
      OPENAI_API_BASE=<your_chat_api_base>
      OPENAI_API_KEY=<replace_with_your_openai_api_key>

      # EMBEDDING MODEL:
      # TAKE siliconflow as an example, you can use other providers.
      # Note: embedding requires litellm_proxy prefix
      EMBEDDING_MODEL=litellm_proxy/BAAI/bge-large-en-v1.5
      LITELLM_PROXY_API_KEY=<replace_with_your_siliconflow_api_key>
      LITELLM_PROXY_API_BASE=https://api.siliconflow.cn/v1

配置示例：DeepSeek 设置
-------------------------------------

许多用户在配置 DeepSeek 时会遇到错误。这里给出一个完整可用的示例：

   .. code-block:: Properties

      # CHAT MODEL: Using DeepSeek Official API
      CHAT_MODEL=deepseek/deepseek-chat
      DEEPSEEK_API_KEY=<replace_with_your_deepseek_api_key>

      # EMBEDDING MODEL: Using SiliconFlow for embedding since DeepSeek has no embedding model.
      # Note: embedding requires litellm_proxy prefix
      EMBEDDING_MODEL=litellm_proxy/BAAI/bge-m3
      LITELLM_PROXY_API_KEY=<replace_with_your_siliconflow_api_key>
      LITELLM_PROXY_API_BASE=https://api.siliconflow.cn/v1

必需参数包括：

- `CHAT_MODEL`：聊天模型的模型名。

- `EMBEDDING_MODEL`：嵌入模型的模型名。

- `OPENAI_API_BASE`：API 的基础 URL。若 `EMBEDDING_MODEL` 不以 `litellm_proxy/` 开头，则聊天与嵌入模型共用该地址；否则仅用于 `CHAT_MODEL`。

可选参数（当嵌入模型与 `CHAT_MODEL` 来自不同服务商时必需）：

- `LITELLM_PROXY_API_KEY`：嵌入模型的 API key，当 `EMBEDDING_MODEL` 以 `litellm_proxy/` 开头时必需。

- `LITELLM_PROXY_API_BASE`：嵌入模型的基础 URL，当 `EMBEDDING_MODEL` 以 `litellm_proxy/` 开头时必需。

**注意：** 如果你的嵌入模型与聊天模型来自不同服务商，记得给 `EMBEDDING_MODEL` 名称加上 `litellm_proxy/` 前缀。


`CHAT_MODEL` 与 `EMBEDDING_MODEL` 参数会被传入 LiteLLM 的 completion 函数。

因此，使用不同服务商提供的模型时，请先查阅 LiteLLM 的接口配置。模型名必须与 LiteLLM 允许的名称一致。

此外，你还需要为相应模型服务商设置附加参数，参数名必须与 LiteLLM 要求的一致。

例如，使用 DeepSeek 模型时需要按如下方式设置：

   .. code-block:: Properties

      # For some models LiteLLM requires a prefix to the model name.
      CHAT_MODEL=deepseek/deepseek-chat
      DEEPSEEK_API_KEY=<replace_with_your_deepseek_api_key>

另外，使用推理模型时，响应中可能包含思考过程。这种情况下需要设置如下环境变量：

   .. code-block:: Properties

      REASONING_THINK_RM=True

更多 LiteLLM 要求的细节请参阅 `LiteLLM 官方文档 <https://docs.litellm.ai/docs>`_。

配置示例 2：Azure OpenAI 设置
-------------------------------------------
以下是基于 `LiteLLM 官方文档 <https://docs.litellm.ai/docs>`_ 专门针对 Azure OpenAI 的配置示例：

如果你使用 Azure OpenAI，以下是参照 `LiteLLM Azure OpenAI 文档 <https://docs.litellm.ai/docs/providers/azure/>`_ 使用 Python SDK 的可用示例：

   .. code-block:: Properties

      from litellm import completion
      import os

      # Set Azure OpenAI environment variables
      os.environ["AZURE_API_KEY"] = "<your_azure_api_key>"
      os.environ["AZURE_API_BASE"] = "<your_azure_api_base>"
      os.environ["AZURE_API_VERSION"] = "<version>"

      # Make a request to your Azure deployment
      response = completion(
        "azure/<your_deployment_name>",
        messages = [{ "content": "Hello, how are you?", "role": "user" }]
      )

要与上面的 Python SDK 示例对齐，你可以根据 `response` 的模型设置来配置 `CHAT_MODEL`，并把相应的 `os.environ` 变量写入本地 `.env` 文件，如下所示：

   .. code-block:: Properties

      cat << EOF > .env
      # CHAT MODEL: Azure OpenAI via LiteLLM
      CHAT_MODEL=azure/<your_deployment_name>
      AZURE_API_BASE=https://<your_azure_base>.openai.azure.com/
      AZURE_API_KEY=<your_azure_api_key>
      AZURE_API_VERSION=<version>

      # EMBEDDING MODEL: Using SiliconFlow via litellm_proxy
      EMBEDDING_MODEL=litellm_proxy/BAAI/bge-large-en-v1.5
      LITELLM_PROXY_API_KEY=<your_siliconflow_api_key>
      LITELLM_PROXY_API_BASE=https://api.siliconflow.cn/v1
      EOF

该配置让你通过 LiteLLM 调用 Azure OpenAI，同时嵌入模型使用外部服务商（如 SiliconFlow）。

如果你的 `Azure OpenAI API Key`` 支持嵌入模型，可以参考以下配置示例。

   .. code-block:: Properties

      cat << EOF  > .env
      EMBEDDING_MODEL=azure/<Model deployment supporting embedding>
      CHAT_MODEL=azure/<your deployment name>
      AZURE_API_KEY=<replace_with_your_openai_api_key>
      AZURE_API_BASE=<your_unified_api_base>
      AZURE_API_VERSION=<azure api version>

执行环境配置
===================================

Coder 环境配置（Docker vs. Conda）

RD-Agent 的 coder 可以在不同的环境中执行代码。你可以通过在 ``.env`` 文件中设置环境变量来控制这一行为。这有助于在本地 Conda 环境与隔离的 Docker 容器之间切换。

要配置环境，请根据你运行的场景在 ``.env`` 文件中加入相应行。

**模型（量化）场景：**

执行环境由 ``MODEL_COSTEER_ENV_TYPE`` 变量决定，该变量由 ``rdagent/components/coder/model_coder/conf.py`` 读取。

*   **使用 Docker** （推荐的隔离执行方式）：

    .. code-block:: properties

       MODEL_COSTEER_ENV_TYPE=docker

*   **使用 Conda** （在本地 Conda 环境中运行）：

    .. code-block:: properties

       MODEL_COSTEER_ENV_TYPE=conda

**数据科学场景：**

执行环境由 ``DS_CODER_COSTEER_ENV_TYPE`` 变量决定，该变量由 ``rdagent/components/coder/data_science/conf.py`` 读取。

*   **使用 Docker** （推荐的隔离执行方式）：

    .. code-block:: properties

       DS_CODER_COSTEER_ENV_TYPE=docker

*   **使用 Conda** （在本地 Conda 环境中运行）：

    .. code-block:: properties

       DS_CODER_COSTEER_ENV_TYPE=conda


持久化制品安全
===========================

RD-Agent 会为会话、日志、缓存、摘要与知识库持久化 Python 对象。这些对象使用带签名的序列化封装。RD-Agent 在调用 Python pickle 或 dill 反序列化之前会先校验签名，默认拒绝未签名或被篡改的制品。

签名密钥在首次使用时自动创建于
``~/.rdagent/artifact_signing.key``，权限为仅属主可读写。如果现有的会话和知识库必须保持可读，请备份此文件。丢失或轮换密钥会导致旧密钥签名的制品不可用。

以下环境变量控制制品校验：

.. list-table::
   :header-rows: 1
   :widths: 32 28 70

   * - 环境变量
     - 默认值
     - 说明
   * - ``ARTIFACT_SIGNING_KEY``
     - 空
     - 可选的签名密钥，至少 32 字节。共享持久化制品的多个受信任 RD-Agent 进程应使用相同取值。建议使用密钥管理器，而不是提交到仓库或 ``.env`` 文件。
   * - ``ARTIFACT_SIGNING_KEY_PATH``
     - ``~/.rdagent/artifact_signing.key``
     - 未配置 ``ARTIFACT_SIGNING_KEY`` 时自动生成本地签名密钥的路径。
   * - ``ALLOW_UNSAFE_LEGACY_PICKLE``
     - ``false``
     - 允许未签名的旧版 pickle 与 dill 制品。仅在导入来源完全可信的制品时临时开启。

请将签名密钥保存在日志、缓存、上传、workspace 及其他共享制品目录之外。不要把它挂载进执行生成代码或其他不可信代码的容器。能访问签名密钥等同于获得了创建宿主进程所信任制品的权限。

共享文件系统与多主机
-------------------------------------

自动生成的密钥是单机安装级的。如果多个受信任的主机读写相同的会话、日志、缓存或知识库，请在每台主机上通过部署密钥管理器配置相同的 ``ARTIFACT_SIGNING_KEY``。用不同密钥写入的制品会因签名校验失败而拒绝反序列化。

旧制品迁移
-------------------------

早期 RD-Agent 版本创建的未签名制品默认会被拒绝。旧的缓存条目按缓存未命中处理并重建，不会执行其内容。对会话、日志、摘要和知识库：

#. 核实制品来源，并限制其目录的写权限。
#. 同时备份制品和新的签名密钥。
#. 在隔离的可信环境中临时设置 ``ALLOW_UNSAFE_LEGACY_PICKLE=true``。
#. 加载制品并让相应工作流保存新快照，或将所需数据导出为不可执行格式。
#. 迁移完成后立即关闭 ``ALLOW_UNSAFE_LEGACY_PICKLE``。

绝不要对下载的压缩包、共享目录或任何其他用户/服务可写的路径启用旧制品加载。HMAC 校验只能证明制品由签名密钥持有者写入，并不能让任意 pickle 本身变得安全。

容器结果格式
------------------------

生成代码/容器代码与宿主进程之间传递的结果不再使用 pickle。受支持的值类型通过 JSON 清单和类型化文件传输：pandas 表格用 Parquet，数值数组用 ``allow_pickle=False`` 的 NPY，简单值用 JSON 或文本。不受支持的 Python 对象类型会被拒绝而不是在宿主端反序列化。Qlib 表格结果与 Kaggle 验证缓存数据均以 Parquet 存储。


自定义时间段配置（训练 / 验证 / 测试）
=========================================================

RD-Agent 现在支持用户自定义训练、验证与测试（回测）的时间段。用户可以在 ``.env`` 文件中通过环境变量进行定制，具体取决于所执行的场景。

该功能让你无需修改代码或 YAML 配置，即可在不同时间范围上灵活运行实验。

Fin-Factor 场景
-------------------

运行 **fin_factor** 场景时，可以使用以下环境变量配置时间段。这些变量由 Factor 相关的 PropSettings 读取，直接影响执行流程。

按需在 ``.env`` 文件中加入以下条目：

.. code-block:: properties

   QLIB_FACTOR_TRAIN_START=<train start date, default is 2008-01-01>
   QLIB_FACTOR_TRAIN_END=<train end date, default is 2014-12-31>
   QLIB_FACTOR_VALID_START=<valid start date, default is 2015-01-01>
   QLIB_FACTOR_VALID_END=<valid end date, default is 2016-12-31>
   QLIB_FACTOR_TEST_START=<test / backtest start date, default is 2017-01-01>
   QLIB_FACTOR_TEST_END=<test / backtest end date, default is 2020-12-31>

Fin-Model 场景
------------------

运行 **fin_model** 场景时，模型训练、验证与测试时间段可以通过以下环境变量独立配置：

.. code-block:: properties

   QLIB_MODEL_TRAIN_START=<train start date, default is 2008-01-01>
   QLIB_MODEL_TRAIN_END=<train end date, default is 2014-12-31>
   QLIB_MODEL_VALID_START=<valid start date, default is 2015-01-01>
   QLIB_MODEL_VALID_END=<valid end date, default is 2016-12-31>
   QLIB_MODEL_TEST_START=<test / backtest start date, default is 2017-01-01>
   QLIB_MODEL_TEST_END=<test / backtest end date, default is 2020-12-31>

这些设置在模型训练与评估期间使用，直接影响执行流程。

Fin-Quant 场景
------------------

运行 **fin_quant** 场景时，RD-Agent 支持同时为因子、模型与量化阶段配置时间段。

**注意：** ``QLIB_QUANT_*`` 变量仅用于前端 UI 展示，**不会** 影响实际执行流程。

可以在 ``.env`` 文件中配置以下变量：

.. code-block:: properties

   QLIB_FACTOR_TRAIN_START=<train start date, default is 2008-01-01>
   QLIB_FACTOR_TRAIN_END=<train end date, default is 2014-12-31>
   QLIB_FACTOR_VALID_START=<valid start date, default is 2015-01-01>
   QLIB_FACTOR_VALID_END=<valid end date, default is 2016-12-31>
   QLIB_FACTOR_TEST_START=<test / backtest start date, default is 2017-01-01>
   QLIB_FACTOR_TEST_END=<test / backtest end date, default is 2020-12-31>

   QLIB_MODEL_TRAIN_START=<train start date, default is 2008-01-01>
   QLIB_MODEL_TRAIN_END=<train end date, default is 2014-12-31>
   QLIB_MODEL_VALID_START=<valid start date, default is 2015-01-01>
   QLIB_MODEL_VALID_END=<valid end date, default is 2016-12-31>
   QLIB_MODEL_TEST_START=<test / backtest start date, default is 2017-01-01>
   QLIB_MODEL_TEST_END=<test / backtest end date, default is 2020-12-31>

   QLIB_QUANT_TRAIN_START=<train start date, default is 2008-01-01>
   QLIB_QUANT_TRAIN_END=<train end date, default is 2014-12-31>
   QLIB_QUANT_VALID_START=<valid start date, default is 2015-01-01>
   QLIB_QUANT_VALID_END=<valid end date, default is 2016-12-31>
   QLIB_QUANT_TEST_START=<test / backtest start date, default is 2017-01-01>
   QLIB_QUANT_TEST_END=<test / backtest end date, default is 2020-12-31>

这一配置让前端在不同阶段展示一致的时间段信息，同时保持执行逻辑不变。


配置（已废弃）
=========================

运行应用前，请在项目根目录创建一个 `.env` 文件，并按需添加环境变量。

如果你使用这个已废弃的版本，需要把 `BACKEND` 设为 `rdagent.oai.backend.DeprecBackend`。

   .. code-block:: Properties

      BACKEND=rdagent.oai.backend.DeprecBackend

以下是其他一些可用的配置选项：

OpenAI API
------------

以下是使用 OpenAI API 的用户的标准配置。

   .. code-block:: Properties

      OPENAI_API_KEY=<your_api_key>
      EMBEDDING_MODEL=text-embedding-3-small
      CHAT_MODEL=gpt-4-turbo

Azure OpenAI
------------

以下是使用该 API 的用户的标准配置环境变量。

   .. code-block:: Properties

      USE_AZURE=True

      EMBEDDING_OPENAI_API_KEY=<replace_with_your_azure_openai_api_key>
      EMBEDDING_AZURE_API_BASE=  # The endpoint for the Azure OpenAI API.
      EMBEDDING_AZURE_API_VERSION=  # The version of the Azure OpenAI API.
      EMBEDDING_MODEL=text-embedding-3-small

      CHAT_OPENAI_API_KEY=<replace_with_your_azure_openai_api_key>
      CHAT_AZURE_API_BASE=  # The endpoint for the Azure OpenAI API.
      CHAT_AZURE_API_VERSION=  # The version of the Azure OpenAI API.
      CHAT_MODEL=  # The model name of the Azure OpenAI API.

使用 Azure Token Provider
--------------------------

如果你使用 Azure token provider，需要把 `CHAT_USE_AZURE_TOKEN_PROVIDER` 与 `EMBEDDING_USE_AZURE_TOKEN_PROVIDER` 环境变量设为 `True`，然后
使用 `Azure 配置一节 <installation_and_configuration.html#azure-openai>`_ 提供的环境变量。


☁️ Azure 配置
- 安装 Azure CLI：

   ```sh
   curl -L https://aka.ms/InstallAzureCli | bash
   ```

- 登录 Azure：

   ```sh
   az login --use-device-code
   ```

- `exit` 并重新登录你的环境（此步骤可能并非必要）。


配置列表
------------------

.. TODO: use `autodoc-pydantic` .

- OpenAI API 设置

.. list-table::
   :header-rows: 1

   * - 配置项
     - 含义
     - 默认值
   * - OPENAI_API_KEY
     - 聊天与嵌入模型共用的 API key
     - None
   * - EMBEDDING_OPENAI_API_KEY
     - 为嵌入模型使用不同的 API key
     - None
   * - CHAT_OPENAI_API_KEY
     - 为聊天模型使用不同的 API key
     - None
   * - EMBEDDING_MODEL
     - 嵌入模型名称
     - text-embedding-3-small
   * - CHAT_MODEL
     - 聊天模型名称
     - gpt-4-turbo
   * - EMBEDDING_AZURE_API_BASE
     - Azure OpenAI API 的基础 URL
     - None
   * - EMBEDDING_AZURE_API_VERSION
     - Azure OpenAI API 版本
     - None
   * - CHAT_AZURE_API_BASE
     - Azure OpenAI API 的基础 URL
     - None
   * - CHAT_AZURE_API_VERSION
     - Azure OpenAI API 版本
     - None
   * - USE_AZURE
     - 使用 Azure OpenAI 时为 True
     - False
   * - CHAT_USE_AZURE_TOKEN_PROVIDER
     - 聊天模型使用 Azure Token Provider 时为 True
     - False
   * - EMBEDDING_USE_AZURE_TOKEN_PROVIDER
     - 嵌入模型使用 Azure Token Provider 时为 True
     - False

- 全局设置

.. list-table::
   :header-rows: 1

   * - 配置项
     - 含义
     - 默认值
   * - max_retry
     - 最大重试次数
     - 10
   * - retry_wait_seconds
     - 重试前等待的秒数
     - 1
   * - log_trace_path
     - 日志 trace 文件路径
     - None
   * - log_llm_chat_content
     - 是否记录聊天内容
     - True


- 缓存设置

.. TODO: update Meaning for caches

.. list-table::
   :header-rows: 1

   * - 配置项
     - 含义
     - 默认值
   * - dump_chat_cache
     - 是否落盘聊天缓存
     - False
   * - dump_embedding_cache
     - 是否落盘嵌入缓存
     - False
   * - use_chat_cache
     - 是否使用聊天缓存
     - False
   * - use_embedding_cache
     - 是否使用嵌入缓存
     - False
   * - prompt_cache_path
     - 提示词缓存路径
     - ./prompt_cache.db
   * - max_past_message_include
     - 最多包含的历史消息数
     - 10




加载配置
---------------------

为方便用户，我们提供了名为 `rdagent` 的 CLI 入口，它会自动运行 `load_dotenv()` 从 `.env` 文件加载环境变量。
但对其他脚本此功能默认未启用。我们建议用户按以下步骤加载环境：


- ⚙️ 环境配置
    - 把 `.env` 文件放在 `.env.example` 所在目录。
        - `.env.example` 包含使用 OpenAI API 的用户所需的环境变量（注意 `.env.example` 只是示例文件，最终使用的是 `.env`）。

    - 导出 .env 文件中的每个变量：

      .. code-block:: sh

          export $(grep -v '^#' .env | xargs)

    - 如果想修改默认环境变量，可参照上述配置编辑 `.env` 文件。
