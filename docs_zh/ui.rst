==============
用户界面
==============


简介
============

RD-Agent 会在 R&D 过程中产生一些日志。这些日志对调试和理解 R&D 过程非常有用。然而，只看终端日志不够直观。RD-Agent 提供了一个 Web 应用作为 UI 来可视化 R&D 过程。你可以轻松查看 R&D 过程并更好地理解它。

Streamlit UI
============

启动 Web 应用
-------------

在 `RD-Agent/` 目录下运行：

.. code-block:: bash

    rdagent ui --port <port> --log-dir <log_dir like "log/"> [--debug]

这会在 `http://localhost:<port>` 上启动一个 Web 应用。

**注意**：log_dir 参数不是必需的。你可以在 Web 应用中手动输入 log_path。如果设置了 log_dir 参数，就可以在 Web 应用中方便地切换不同的 log_path。

--debug 是可选参数，会在侧边栏显示“单步运行（Single Step Run）”按钮，并在 Web 应用中显示已保存对象的信息。

使用 Web 应用
--------------

1. 打开侧边栏。

.. TODO: update these

2. 选择你想展示的场景。有一些预定义场景：
    - Qlib Model
    - Qlib Factor
    - Data Mining
    - Model from Paper
    - Kaggle

3. 点击 `Config⚙️` 按钮并输入日志路径（如果设置了 log_dir 参数，可以从下拉列表选择 log_path）。

4. 点击 Config⚙️ 下方的按钮来展示场景执行过程。按钮包括：
    - All Loops：展示完整的场景执行过程。
    - Next Loop：展示一个成功的 **R&D Loop**。
    - One Evolving：展示 **开发** 部分的一个 **evolving** 步骤。
    - refresh logs：清空已展示的日志。


Flask Web UI
============

RD-Agent 还提供了一个独立前端，位于 ``web/``，由 ``rdagent server_ui`` 启动的 Flask 日志
服务器支撑。该 UI 提供实时 trace、上传、流程控制与用户交互 API。

构建与启动
---------------

安装前端依赖并构建静态资源：

.. code-block:: bash

    cd web
    npm install
    npm run build:flask
    cd ..

生成的资源默认从 ``./git_ignore_folder/static`` 提供。
启动服务器前设置 ``UI_STATIC_PATH`` 可使用其他目录。

本地启动服务器：

.. code-block:: bash

    export UI_SERVER_AUTH_TOKEN='<a-long-random-token>'
    rdagent server_ui --port 19899

然后打开一次 ``http://127.0.0.1:19899/?token=<a-long-random-token>``。
服务器默认监听 localhost。即使在 localhost 上也需要认证，
因为恶意网站可以向本地服务发送请求。
用 ``python -c 'import secrets; print(secrets.token_urlsafe(32))'`` 生成 token。

远程访问与认证
--------------------------------

要从远程访问 Flask Web UI，请显式选择非本地地址并配置长的随机认证 token：

.. code-block:: bash

    export UI_SERVER_AUTH_TOKEN='<a-long-random-token>'
    rdagent server_ui --port 19899 --host 0.0.0.0

除非设置了 ``UI_SERVER_AUTH_TOKEN``，否则服务器拒绝在包括 localhost 在内的任何地址启动。
打开以下 URL 一次以建立已认证的浏览器会话：

.. code-block:: text

    http://<server-host>:19899/?token=<a-long-random-token>

服务器把 token 存入 HTTP-only、同站 cookie 后重定向到 ``/``。API 客户端可以不用 cookie，
直接提供同一 token：

.. code-block:: text

    Authorization: Bearer <a-long-random-token>

远程可访问的部署请放在 HTTPS 反向代理之后。避免把带有初始 token 的 URL 记录进代理日志，
也不要通过不可信渠道分享它。通过 CLI 启动服务器时，``--host`` 控制监听地址；
直接调用后端入口时，``UI_SERVER_HOST`` 是对应的默认值。

CORS 默认关闭。如果浏览器前端托管在其他源上，请配置显式 JSON 白名单：

.. code-block:: bash

    export UI_CORS_ALLOWED_ORIGINS='["https://ui.example.com"]'

源必须是精确的 HTTP(S) 源，包括非默认端口。通配符与 URL 路径会被拒绝。
源不可信的 API 请求会在处理函数执行前被拒绝。Cookie 认证的 POST 需要同源或白名单中的
``Origin``；缺少 ``Origin`` 时需要可信的 ``Referer``。缺少来源信息的请求会被拒绝。
非浏览器客户端与内部 trace 发布者必须使用 Bearer 认证。被允许的跨源客户端仍需认证。
如果反向代理改变了主机或协议，请把浏览器可见的精确源加入白名单；任意转发头不被信任。

已认证的操作者可以启动会生成并执行代码的任务。请在最小权限、限制网络出口、
不向生成代码暴露宿主机凭据或 Docker socket 的隔离环境中运行 worker。

配置
-------------

Flask Web UI 支持以下环境变量：

.. list-table::
   :header-rows: 1
   :widths: 30 25 70

   * - 环境变量
     - 默认值
     - 说明
   * - ``UI_STATIC_PATH``
     - ``./git_ignore_folder/static``
     - 存放已构建 Web UI 资源的目录。
   * - ``UI_TRACE_FOLDER``
     - ``./git_ignore_folder/traces``
     - 存放生成的 trace 数据与进程日志的目录。
   * - ``UI_UPLOAD_FOLDER``
     - ``./git_ignore_folder/uploads``
     - 上传输入文件的隔离目录。请与 trace 目录分开挂载、备份与清理。
   * - ``UI_SERVER_HOST``
     - ``127.0.0.1``
     - 后端入口使用的默认主机。通过 CLI 启动服务器时使用 ``server_ui --host``。
   * - ``UI_SERVER_AUTH_TOKEN``
     - 空
     - Bearer/cookie 认证 token。所有绑定（包括 localhost）都必须设置。
   * - ``UI_CORS_ALLOWED_ORIGINS``
     - ``[]``
     - 允许的浏览器源 JSON 列表。为空时关闭 CORS。
   * - ``UI_MAX_UPLOAD_MB``
     - ``20``
     - 完整 HTTP 请求（包括所有文件与表单数据）的最大体积（MiB）。
   * - ``UI_LOAD_LEGACY_PICKLE_TRACES``
     - ``false``
     - 启动时是否反序列化已持久化的 pickle trace。仅对完全可信的 trace 目录开启。

上传与 trace 安全
-----------------------

``/upload`` API 在创建任务之前会拒绝 URL 与服务器路径文本输入。通用模型实现要求恰好一个上传的研报。
请先通过可信流程下载研报，再上传实际文件。这移除了任意的研报抓取 API 入口；
但并不会对授权任务生成的代码做沙箱隔离。

上传的输入文件存放在 ``UI_TRACE_FOLDER`` 之外，因此不会被当作已持久化的 trace 发现并反序列化。
以 ``.dill``、``.pickle``、``.pkl``、``.py``、``.pyc`` 或 ``.pyo`` 结尾的上传会被拒绝。
以这些格式作为上传输入的工作流必须转换为不可执行的数据格式，或通过其他可信机制提供。

旧版 pickle trace 加载默认关闭，因为反序列化 pickle 可能执行代码。重启后，历史 trace 仍可能
出现在历史列表中，但其保存的消息不会被加载。要浏览可信的历史 trace，请显式开启：

.. code-block:: bash

    export UI_LOAD_LEGACY_PICKLE_TRACES=true
    rdagent server_ui --port 19899

仅当 ``UI_TRACE_FOLDER`` 下所有文件都可信、且该目录不可被不可信用户或服务写入时才开启。

数据科学 trace 的分享链接不再接受 URL 可控的 ``log_folder``。链接可以保留所选 trace，
但接收者必须在 UI 中配置或选择对应的日志目录。
