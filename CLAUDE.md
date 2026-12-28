# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> 本文件面向在本仓库工作的 AI 编程助手（Claude Code），仿照 [../qlib/CLAUDE.md](../qlib/CLAUDE.md) 的风格：**精确的代码地图 + 约定 + 踩坑点**。用户教程见官方 [README.md](README.md) 与 [docs/](docs/)（中文镜像 [docs_zh/](docs_zh/README.md)）。

RD-Agent 是微软开源的 **R&D 自动化智能体框架**：用 LLM 循环执行「提出假设 (R) → 实现实验 (D) → 真实环境验证 → 从反馈进化」。语言 Python ≥3.10（CI 测 3.10/3.11），组件间用 **pydantic-settings + 类名字符串反射** 解耦。当前版本 1.0.0（上游 microsoft/RD-Agent main；本仓库为 QUANTSHEEP fork，分支与同步约定见下节）。

---

## 分支与同步约定（QUANTSHEEP fork）

本仓库是 [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) 在 [QUANTSHEEP](https://github.com/QUANTSHEEP) 组织下的 fork，与本地 qlib 仓库（`q:\QUANTSHEEP\qlib`）采用**同一套双分支结构**：

| 分支 | 用途 | 规则 |
|---|---|---|
| `main` | 官方镜像，只做同步 | **禁止提交任何本地改动**，保持与上游可 fast-forward |
| `custom` | 本地修改分支 | 本文件、[docs_zh/](docs_zh/README.md) 等全部自加内容都在这里，日常开发提交到此分支 |

- remote：`origin` = `git@github.com:QUANTSHEEP/RD-Agent.git`（SSH，fork）、`upstream` = `https://github.com/microsoft/RD-Agent.git`（HTTPS，官方）。本地 `main` 跟踪 `upstream/main`，`custom` 跟踪 `origin/custom`。
- 日常同步官方（PowerShell）：

```powershell
cd q:\QUANTSHEEP\RD-Agent
git switch main
git pull                 # 从 upstream（microsoft）拉最新
git push origin main     # 推回 fork，保持 GitHub 侧 main 不掉队
git switch custom
git merge main           # 官方更新带入 custom（也可 rebase，固定一种即可）
```

- 也可在 GitHub fork 页面点「Sync fork」按钮同步 main，然后本地 `git pull origin main`。
- 回馈官方：从 `custom` 切一条干净分支向 `microsoft/RD-Agent:main` 发 PR（commit message 遵循 conventional commits，见 §11 第 6 条）。
- ⚠️ `CLAUDE.md` / `docs_zh/` 仅存在于 `custom`；上游若将来新增同名路径，merge 时是正常冲突（双方均已跟踪），按块取舍即可。

---

## 0. 一分钟心智模型

一次 R&D 自动化 = 一个 **RDLoop**（步骤由类方法自动注册，见 §4）。每个循环内：

```
HypothesisGen._propose()   提出假设（基于 Trace 历史 + KnowledgeBase）
   ↓
Hypothesis2Experiment._exp_gen()   假设 → Experiment（含 Factor/Model 任务描述）
   ↓
CoSTEER.coder.coding()   进化式编码：生成/修复代码，FBWorkspace 内多轮自我进化（evolving_n 次）
   ↓
Runner.running()   在 Env(Docker/Conda) 里跑实验，产出 result（回测指标/评测分数）
   ↓
Experiment2Feedback.feedback()   result + 期望 → HypothesisFeedback(decision) → 写回 Trace，进入下一循环
```

所有组件由 `BasePropSetting` 里的**类名字符串**经 `import_class` 反射实例化（[rdagent/components/workflow/rd_loop.py:33](rdagent/components/workflow/rd_loop.py#L33)），与 qlib 的 `init_instance_by_config` 同一思想——**新增组件必须保持"类名字符串可指到"**。

---

## 1. 与 qlib 的关系（本项目最关心的问题）

**两个独立的仓库，不共享代码**；但 RD-Agent 的量化场景（`rdagent fin_factor / fin_model / fin_quant`，即 RD-Agent(Q) 论文）**把 qlib 当作因子/模型的验证与回测引擎**。**qlib 不一定要 Docker**——最终回测由 `.env` 的 `MODEL_COSTEER_ENV_TYPE=docker|conda` 切换（[rdagent/components/coder/model_coder/conf.py:12](rdagent/components/coder/model_coder/conf.py#L12)，**代码默认 `conda`**，与文档"推荐 docker"不一致；因子回测的 `QlibFBWorkspace.execute` 也读同一个开关，[rdagent/scenarios/qlib/experiment/workspace.py:19](rdagent/scenarios/qlib/experiment/workspace.py#L19)）：

1. **Conda 路径（默认）**：`QlibCondaEnv`（[rdagent/utils/env.py:855](rdagent/utils/env.py#L855)）首次运行自动 `conda create -n rdagent4qlib python=3.10` 并 `pip install git+…/qlib.git@2fb9380b + catboost xgboost tables torch`，执行时把该环境 bin 目录前插 PATH 后 `shell=True` 跑 `qrun`。数据无挂载、直接读本地 `~/.qlib/qlib_data/cn_data`。⚠️ 装的仍是上游 pin 版；想用本地 custom qlib，`conda activate rdagent4qlib && pip install -e <本地qlib路径>` 即可覆盖（prepare 发现环境已存在就不再装）。
2. **Docker 路径（显式选 `docker`）**：[rdagent/scenarios/qlib/docker/Dockerfile](rdagent/scenarios/qlib/docker/Dockerfile) 基于官方 pytorch 镜像 clone qlib pin `2fb9380b` 构建镜像 `local_qlib:latest`（[rdagent/utils/env.py:1042](rdagent/utils/env.py#L1042) `QlibDockerConf`），宿主 `~/.qlib/` 挂到容器 `/root/.qlib/`。换 qlib **代码**需改 Dockerfile 或 `QLIB_DOCKER_IMAGE` 指向自建镜像。
3. **因子编码器自测与 Docker 无关**：跑 LLM 生成的 `factor.py` 是 `subprocess` + `FACTOR_CoSTEER_PYTHON_BIN`（默认 `python`）在当前进程环境裸跑（[rdagent/components/coder/factor_coder/factor.py:169](rdagent/components/coder/factor_coder/factor.py#L169)），确保当前环境有 pandas 等依赖即可。

⚠️ 两个坑 + Windows 现状：① Makefile `make init-qlib-env` 建的环境叫 `qlibRDAgent`，与代码实际用的 `rdagent4qlib` **对不上**，该 target 已过时；② 官方 CI 仅测 Linux，`LocalEnv`/`QlibCondaEnv` 原版在 Windows 上有 4 处硬伤（`conda run … env|grep` 探测、`:` 拼 PATH、`select.poll`、GBK 解码子进程输出 + `/bin/sh` timeout 包装 + symlink 需特权）——**本 clone 已在 custom 分支打齐补丁（现 6 处 `NOTE(windows-compat)` 标记：572fe2e8 修 ①探测②PATH③junction④utf-8/timeout，本次补 ⑤live_output 在 Windows 用双线程泵实时流式（此前回退 `communicate()` 只能事后全量输出）⑥探测结果按行过滤，防 conda WARNING/banner 混入 bin_path）**，并用环境 `rdagent4qlib`（py3.12 + 本仓库 custom qlib editable，含 lightgbm/catboost/xgboost/tables/torch-cpu/pyarrow + loguru/psutil/rich/pydantic-settings/openai/litellm/tiktoken/regex/fuzzywuzzy 等冒烟依赖）实测通过 `qrun -h` 真实调用链；另有一轮 10/10 定点冒烟：父 PATH 继承 + bin_path 注入解析、stdout/stderr 双线程实时捕获、CondaConf 探测 1.4s 出干净 bin_path、rdagent4qlib 内 `import qlib` 成功。**PATH 继承修复后不再必须先 `conda activate rdagent4qlib` 再启动**（无 activate 直接跑通，保留习惯亦可）；**注意本地执行无硬超时**（GNU timeout 包装被跳过，仅事后告警）。上游 merge 后若 env.py 冲突，优先保住这 6 处标记。

RD-Agent 自身**不依赖 qlib 包**（requirements 里没有）；qlib 相关表达式/因子模板硬编码在 [rdagent/utils/qlib.py](rdagent/utils/qlib.py)（ALPHA20/ALPHA158 表达式字典）与 [rdagent/scenarios/qlib/experiment/factor_template|model_template](rdagent/scenarios/qlib/experiment/) 的 YAML 里。

⚠️ **官方仅支持 Linux**（README/PyPI platform 标签都是 Linux）。本机是 Windows：量化场景的 conda 路径已经 custom 分支补丁修好（见上），**无需 Docker**；Docker 路径需要 Docker Desktop。Streamlit/Flask UI 可在 Windows 直接起。

---

## 2. 仓库布局

| 路径 | 作用 |
|---|---|
| [rdagent/core/](rdagent/core/) | **抽象基类**（§3）：Scenario/Task/Experiment/Workspace/HypothesisGen/Developer/Feedback + 全局配置 `RD_AGENT_SETTINGS` |
| [rdagent/components/](rdagent/components/) | **可复用实现**：`agent/`(PAIAgent/RAG)、`coder/`(CoSTEER 家族:factor/model/data_science/finetune/rl)、`proposal/`、`runner/`(CachedRunner)、`knowledge_management/`、`workflow/`(RDLoop 骨架) |
| [rdagent/scenarios/](rdagent/scenarios/) | **场景具体化**：`qlib/`(量化因子/模型)、`data_science/`+`kaggle/`、`general_model/`(论文→模型)、`finetune/`(LLM 微调)、`rl/` |
| [rdagent/app/](rdagent/app/) | **应用入口**（每个场景一个 main，删掉不影响其他）：[cli.py](rdagent/app/cli.py) 用 typer 暴露 `rdagent <命令>`；`qlib_rd_loop/` 是量化四应用 |
| [rdagent/oai/](rdagent/oai/) | **LLM 后端**：`litellm.py`(默认)、`deprec.py`(旧直连)、`pydantic_ai.py`；`BACKEND` env 选择 |
| [rdagent/utils/](rdagent/utils/) | `env.py`(**全部执行环境**:Docker/Conda/Local + 各场景 Conf)、`workflow/loop.py`(LoopBase/LoopMeta)、`qlib.py`(Alpha158 表达式)、`archive.py`(安全解压)、`repo/`、`blob/` |
| [rdagent/log/](rdagent/log/) | `rdagent_logger`、会话 trace 存储(storage.py)、`server/`(Flask 实时后端)、`ui/`(Streamlit)、mle_summary 打分 |
| [web/](web/) | 新版 React 前端（`npm run build:flask` → server_ui 静态资源） |
| [docs/](docs/) / [docs_zh/](docs_zh/README.md) | Sphinx 文档 / 中文镜像（§9 维护坑） |
| [test/](test/) | 按子包组织：core/oai/qlib/scenarios/utils/log/finetune/rl；带 API 调用的测试不打 `offline` 标记 |
| [scenarios 里的 docker/](rdagent/scenarios/qlib/docker/) | 各场景 Dockerfile（qlib/kaggle/DS/mle-bench/FT 各一个） |

**边界约定**（docs/development.rst 官方定义）：`core` 全抽象；`components` 可跨场景复用；`scenarios` 场景内聚、不跨场景复用；`app` 只是入口壳。

---

## 3. 核心抽象（rdagent/core/）

- `Scenario`（[scenario.py](rdagent/core/scenario.py)）：`background` / `rich_style_description` / `get_scenario_all_desc` / `get_runtime_environment`——场景的全部"给 LLM 看的描述"。
- `Task`/`AbsTask`（[experiment.py:34](rdagent/core/experiment.py#L34)）：待实现单元（factor/model/ds子任务）。`version` 区分 qlib 与 kaggle 两套执行协议。
- `Experiment` + `FBWorkspace`（[experiment.py](rdagent/core/experiment.py)）：实验 = `sub_tasks` + `based_experiments`(基线链) + workspace。**`FBWorkspace.inject_files/remove_files` 是唯一合法的文件写入/删除入口**（带路径逃逸校验），别绕过它直接 `write_text/unlink`。
- `Hypothesis` / `HypothesisFeedback`（[proposal.py](rdagent/core/proposal.py)）：假设及带回 `decision` 布尔的反馈；`Trace` 是历史实验链（供下轮 propose 检索）。
- `Developer`（[developer.py](rdagent/core/developer.py)）：coder 与 runner 的共同基类（`develop(exp)`）；`Evaluator` 在 [evaluation.py](rdagent/core/evaluation.py)。
- `RD_AGENT_SETTINGS`（[conf.py:113](rdagent/core/conf.py#L113)）：全局单例（workspace 路径 `git_ignore_folder/RD-Agent_workspace`、pickle 缓存 `pickle_cache/`、并行 `step_semaphore`、签名密钥等）。

---

## 4. RDLoop 与 LoopMeta（**最容易踩的黑魔法**）

[rdagent/utils/workflow/loop.py:34](rdagent/utils/workflow/loop.py#L34) `LoopMeta` 元类 + [rdagent/components/workflow/rd_loop.py:31](rdagent/components/workflow/rd_loop.py#L31) `RDLoop`：

- **子类的每个公开（非下划线）可调用方法 = 一个循环 step**，按定义顺序（含继承链合并）执行；`load/dump` 永远不算 step。给 RDLoop 子类随手加个公开 helper 方法就会**把会话 trace 的步骤序列改坏**（旧会话无法续跑）——helper 一律 `_xxx` 命名。
- `skip_loop_error`（跳过本轮、从 `skip_loop_error_stepname` 继续）与 `withdraw_loop_error` 控制异常恢复；约定**最后一个 step 负责记录信息**。
- 会话持久化：每步完成后 trace 落盘，`rdagent fin_factor path=<log路径>/__session__/… --step_n 1` 可从任意步骤断点续跑（app 入口的 `path/step_n/loop_n/all_duration/checkout` 参数）。
- 并行：`RD_AGENT_SETTINGS.step_semaphore`（int 或按步骤名的 dict）>1 时走子进程协程。

---

## 5. 配置系统（pydantic-settings，处处是前缀）

- 配置全是 `ExtendedBaseSettings`（[rdagent/core/conf.py:14](rdagent/core/conf.py#L14)）子类；**组件选择 = 字符串类路径**（如 `coder: "rdagent.scenarios.qlib.developer.factor_coder.QlibFactorCoSTEER"`），运行期 `import_class` 反射。改场景行为优先改 `.env`，不用改代码。
- 前缀约定（[rdagent/app/qlib_rd_loop/conf.py](rdagent/app/qlib_rd_loop/conf.py)）：`QLIB_FACTOR_*`（fin_factor）、`QLIB_MODEL_*`（fin_model）、`QLIB_QUANT_*`（fin_quant，**只影响 UI 展示不影响执行**）、`DS_*`（数据科学/Kaggle）、`KG_*`、`FT_*`；Docker 细节 `QLIB_DOCKER_*/DS_DOCKER_*/KG_DOCKER_*`。字段名→环境变量名就是 `PREFIX_` + 大写字段名，**拼错静默忽略**，改配置先去对应 conf.py 核对字段名。
- `.env` 由 [rdagent/app/cli.py:13](rdagent/app/cli.py#L13) **在 import 前手动 `load_dotenv(".env")`**（顺序敏感，因为 BaseSettings 在 import 时就实例化）。**直接 `python rdagent/app/xxx.py` 脚本不会自动加载**，官方用 `dotenv run -- python …`。
- 训练/验证/测试时间段：`QLIB_FACTOR_TRAIN_START…TEST_END` 等（默认 2008-01-01 ~ 2020-12-31 切三段），见 docs/installation_and_configuration.rst「Custom Time Segment」。
- LLM：`CHAT_MODEL`/`EMBEDDING_MODEL` + LiteLLM 约定的 key/base 变量；推理模型带思考输出要 `REASONING_THINK_RM=True`。

---

## 6. CoSTEER（进化式编码器，D 的核心）

- 基类在 [rdagent/components/coder/CoSTEER/](rdagent/components/coder/CoSTEER/)：`CoSTEER`(iterative evolving 骨架) + `EvolvingStrategy`(MultiProcess/Sequential) + `knowledge_management`(从成功/失败实现中沉淀知识) + prompts.yaml。
- 场景子类：`factor_coder`（[__init__.py:12](rdagent/components/coder/factor_coder/__init__.py#L12) `FactorCoSTEER`；评测器一大排在 [eva_utils.py](rdagent/components/coder/factor_coder/eva_utils.py)：IC/行数/索引/缺失值/相关性…）、`model_coder`、`data_science/*`、`finetune`、`rl`。
- qlib 因子的具体形态：`FactorTask`(名称/描述/formulation/variables) + `FactorFBWorkspace`（生成 `factor.py`）；qlib 侧合成入口在 [rdagent/scenarios/qlib/developer/factor_runner.py:25](rdagent/scenarios/qlib/developer/factor_runner.py#L25) `QlibFactorRunner`（拼 Alpha158+新因子 → 写 conf.yaml → 容器 `qrun` 回测）。

---

## 7. 执行环境（rdagent/utils/env.py，改运行方式必读）

- 三个家族：`DockerEnv`（[env.py:1192](rdagent/utils/env.py#L1192)）、`LocalEnv` + `CondaEnv` 系、若干场景特化（`QlibDockerEnv/QTDockerEnv/KGDockerEnv/MLEBDockerEnv/FTDockerEnv/BenchmarkDockerEnv`）。
- 每个场景一对 Conf/Env：镜像默认 `local_qlib/local_kg/local_ds/local_mle/local_ft:latest`，由 `build_from_dockerfile=True` + `dockerfile_folder_path` 现场构建；挂载 `mount_path`、入口 `default_entry`（qlib 是 `qrun conf.yaml`）、超时 `running_timeout_period`。
- 容器↔宿主**结果传输禁 pickle**：JSON 清单 + Parquet/NPY(`allow_pickle=False`)/文本（[rdagent/utils/artifact_transport.py](rdagent/utils/artifact_transport.py)）。宿主侧持久化对象（trace/知识库）有 HMAC 签名信封，密钥 `~/.rdagent/artifact_signing.key`（丢了旧会话就打不开；`ALLOW_UNSAFE_LEGACY_PICKLE=true` 仅限可信迁移）。
- 归档解压必须走 [rdagent/utils/archive.py](rdagent/utils/archive.py) 的 `safe_extract_zip/safe_extract_tar`（拒绝对抗性路径/链接/特殊文件/>10000 成员）。

---

## 8. 常用命令

```bash
# 开发环境（pipenv 可用时自动走 pipenv run）
make dev            # pip install -e .[docs,lint,package,test] + pre-commit hook
make lint           # mypy+ruff(仅 rdagent/core)+isort+black+toml-sort
make auto-lint      # isort/black/toml-sort 自动修

# 测试
make test-run                       # 全量(coverage)
make test-run-offline               # 只跑 -m offline（不调 LLM API）
python -m pytest test/qlib/test_model_factor_proposal.py -m offline   # 单文件
python -m pytest test/core -k serial  # 单测试

# 文档
make docs-autobuild                 # sphinx_autobuild docs/
cd docs_zh && python -m sphinx -b html . _build -q   # 中文镜像（见 §9）

# 运行应用（需先配 .env + Docker；rdagent health_check 自检）
rdagent fin_factor | fin_model | fin_quant | fin_factor_report --report-folder=...
rdagent data_science --competition <id>
rdagent ui --port 19899 --log-dir log/ [--data-science]   # Streamlit 看日志
rdagent server_ui --port 19899                            # Flask 实时后端(需 UI_SERVER_AUTH_TOKEN)

# 数据科学测试打分
dotenv run -- python rdagent/log/mle_summary.py grade <log目录的上级>
```

⚠️ lint 的 mypy/ruff **当前只检查 `rdagent/core`**（Makefile 注释：逐步扩大范围）；全仓 black/isort。
⚠️ pytest 配置了 `norecursedirs = workspace`；会调 API 的测试别打 `offline` 标记。

---

## 9. 文档与汉化（docs_zh/）

[docs_zh/](docs_zh/README.md) 是 docs/ 的完整中文镜像（conf.py `language="zh_CN"`；`changelog.md` 不译，会被 `make changelog` 覆盖）。**三个 RST 坑（实测复现）：**

1. 标题下划线按**显示宽度**校验（汉字算 2），纯中文标题下划线宁长勿短，否则 "Title underline too short"。
2. 含中文的表格必须用 `.. list-table::`；simple/grid 表格被 CJK 撑爆列宽报 "Malformed table"（纯 ASCII 表格如 Data Split 框图可保留原样）。
3. 行内标记闭合后不能紧跟全角字符：`` `x`（中文） `` / `**加粗**（注）` / `**因子**是` 都报 "start-string without end-string"；闭合标记后**加一个空格**（全角冒号 `：` 例外，紧跟不报错）。

术语约定与 qlib 一致：概念全译（因子/假设/智能体/副驾驶/场景），类名、模块路径、环境变量、CLI、BibTeX 保留英文；代码块只译 `#` 注释。

---

## 10. 典型"我要改 X，去哪儿"速查

| 我想…… | 去这里 |
|---|---|
| 给量化场景加一个可调参数 | [rdagent/app/qlib_rd_loop/conf.py](rdagent/app/qlib_rd_loop/conf.py)（注意 env_prefix） |
| 改因子假设生成/反馈逻辑 | [rdagent/scenarios/qlib/proposal/](rdagent/scenarios/qlib/proposal/)（factor/model/quant_proposal.py + bandit.py） |
| 改因子/模型的实现与回测执行 | [rdagent/scenarios/qlib/developer/](rdagent/scenarios/qlib/developer/)（coder/runner/feedback） |
| 改 qlib 容器内跑的回测配置 | [rdagent/scenarios/qlib/experiment/factor_template|model_template](rdagent/scenarios/qlib/experiment/) 的 YAML |
| 让 qlib 用本地 custom 分支 | conda 模式最简单：`conda activate rdagent4qlib && pip install -e <本地qlib>`；Docker 模式改 [rdagent/scenarios/qlib/docker/Dockerfile](rdagent/scenarios/qlib/docker/Dockerfile)（pin commit）或 `QLIB_DOCKER_IMAGE` 指向自建镜像 |
| 加新场景 | `scenarios/X/`（Scenario+Experiment+Coder+Runner+Feedback）+ `app/X/`（main）+ cli.py 注册命令 |
| 换 LLM 后端/供应商 | [rdagent/oai/](rdagent/oai/) + `.env` 的 `CHAT_MODEL/EMBEDDING_MODEL/BACKEND` |
| 改循环步骤/断点续跑 | [rdagent/components/workflow/rd_loop.py](rdagent/components/workflow/rd_loop.py) + [rdagent/utils/workflow/loop.py](rdagent/utils/workflow/loop.py)（§4 黑魔法） |
| 改执行环境/挂载/镜像 | [rdagent/utils/env.py](rdagent/utils/env.py) |
| 改 UI | Streamlit: [rdagent/log/ui/](rdagent/log/ui/)；Flask: [rdagent/log/server/](rdagent/log/server/)；前端: [web/](web/) |

---

## 11. 核心约定（改代码前必读）

1. **组件 = 字符串反射**：`BasePropSetting` 里存的类路径必须真实可导入；重命名/移动类时同步改 conf 默认值，否则运行期 `import_class` 才炸。
2. **RDLoop 公开方法即步骤**（§4）——给 loop 子类加方法必须 `_` 开头。
3. **生成的代码与外部输入一律不可信**（docs/development.rst「Security boundaries」）：workspace 文件操作只走 `FBWorkspace.inject_files/remove_files`；子进程用列表参数 + `shell=False`；conda 环境名/Python 版本/比赛 slug 都有校验器；**禁止 `eval()` 解析容器输出**，得分必须是有限数值 JSON（旧字典形最多 `ast.literal_eval`）。
4. **pickle 全链路收紧**：跨容器禁 pickle；宿主持久化对象带 HMAC 签名；`cache_with_pickle` 结果缓存在 `pickle_cache/`——改了类 `__init__` 签名后删掉对应缓存，否则读到旧对象。
5. **产物落 `git_ignore_folder/`**：workspace、上传、trace、静态资源默认都在这里（已被 git 忽略），别把新产物写到别处。
6. 提 PR 前跑 `make lint` + `pre-commit run --all-files`；commit message 遵循 conventional commits（`make changelog` 依赖它生成）。
7. `TODO:` 注释是官方认领任务的入口（`grep -r "TODO:"`）。

---

## 12. 一个最小冒烟（量化因子循环）

```python
# 前置：.env 配好 CHAT_MODEL/EMBEDDING_MODEL；宿主 ~/.qlib/qlib_data/cn_data 就绪
# 本机(2026-12)已配好双环境，从 Q:\QUANTSHEEP\RD-Agent 目录运行：
#   主进程: conda env `rdagent` (py3.12, pip install -e 本仓库, Scripts\rdagent.exe)
#           ⚠️ pip 装完需 pin pandas==2.3.3（pandas 3.x 与 pandarallel 不兼容，已实测踩坑）
#   执行环境: conda env `rdagent4qlib` (py3.12, custom qlib editable + lightgbm/catboost/xgboost/tables/torch)
#   .env 已设 MODEL_COSTEER_ENV_TYPE=conda + FACTOR_COSTEER_PYTHON_BIN=<rdagent4qlib的python>
# 执行环境默认 conda（代码自动建 rdagent4qlib 环境装上游 qlib）；要 Docker 则设 MODEL_COSTEER_ENV_TYPE=docker
from rdagent.app.qlib_rd_loop.conf import FACTOR_PROP_SETTING
from rdagent.app.qlib_rd_loop.factor import FactorRDLoop

loop = FactorRDLoop(FACTOR_PROP_SETTING)
import asyncio
asyncio.run(loop.run(loop_n=1))   # 跑一轮：propose→exp_gen→coding→running→feedback
# 日志在 ./log/<时间戳>/；可视化: rdagent ui --log-dir log/
```

无 Docker/LLM key 时至少可跑离线单测与文档构建验证改动。

**断点续跑实测须知（2026-12-27，六轮实测沉淀）**

1. `--loop-n N` 是**从 loop 0 起的总踢出预算**，不是"再跑 N 轮"——已完成的历史循环照样消耗预算。从第 K 轮续跑剩余 R 轮：预算给 `K + R`。
2. 从**全部步骤走完的检查点**（`<loop>/4_record`）续跑会静默空转 exit 0；从 `<loop>/3_feedback` 等未完成检查点续跑正常。
3. ⚠️ **已知限制**：续跑（`--path`）场景下 `QlibFactorRunner.develop` 命中 pickle 缓存返回与 SOTA 逐位相同的历史结果（禁用 `CACHE_WITH_PICKLE=false` 环境变量也无效），导致续跑的循环"新因子"进不了回测——首轮 fresh 运行不受影响（首轮改进真实有效）。**多轮进化请一次 fresh 启动 `--loop-n N` 跑完，不要用续跑链式推进**；`--path` 仅用于故障恢复后验证。
4. Windows 上因子去重 IC 计算已改串行 `groupby.apply`（pandarallel 不支持 Windows，commit `ae9173ea`）。
5. 运行统一加 `PYTHONUTF8=1`；CLI typer 参数用连字符（`--loop-n`）。
6. ⚠️ **禁止并发多个 fin_factor 运行**（2026-12-28 实测）：两个运行同时跑会抢占共享 `pickle_cache/`、workspace、conda 环境句柄——轻则 spawn worker 连环 `DuplicateHandle WinError 5`（父进程先死/PID 复用），重则整棵进程树被收割（主进程无 traceback 退出码 255）。启动前先确认无残留：`Get-CimInstance Win32_Process -Filter "Name='python.exe'" | ? { $_.CommandLine -match 'fin_factor' }`；发现孤儿运行连同 rdagent4qlib 的残留 worker 一并清理。
7. factor_template 三个 conf 的 `qlib_init` 已注入 `kernels: 4`（2026-12-28，custom 补丁）：默认 `cpu_count()-2`=22 的 spawn 波在该机有间歇性 WinError 5 风险，小池缩短竞争窗口。注意 qlib 数据目录无磁盘表达式缓存（`~/.qlib/qlib_data/cn_data/cache` 不存在），每个 qrun 进程都是冷 spawn。
8. **全链路验证记录（2026-12-28，fresh `--loop-n 5` 五轮全跑完）**：Loop_0 五个经典价量因子 **DECISION=True 真实改进**（IC 0.0311 vs SOTA 0.0306；费后年化超额 0.0565 vs 0.0445，相对 +27%）；Loop_1 因子除法数值不稳定→回测无指标，循环优雅跳过；Loop_2-4 因子实现成功但组合指标与 SOTA 逐位恒等→DECISION=False。**恒等现象已定论（2026-12-28 复盘，非 bug）**：整合路径完全正确——workspace 的 `combined_factors_df.parquet` 含新因子且取值健康，训练矩阵 29/30 列 = 20 Alpha20 表达式 + 静态列，数量精确吻合；新因子在模型里 gain 全为 0 = LightGBM 从未在其上分裂；旁证：Alpha20 自身也有 4 个特征 gain=0，零 gain 属森林正常现象。**结论 = 真冗余**：Alpha20+既有因子已覆盖同源价量信息，后续进化需要真正正交的信号（沿 Loop_4 的 new_hypothesis：路径依赖 OHLCV 分布因子方向）。排查同款问题的方法：读 workspace 的 parquet（列是 `(feature, name)` MultiIndex，注意展平）+ `mlruns/**/params.pkl` 的 `booster.feature_importance('gain')`（LightGBM 会把 MultiIndex 列名改成 `Column_N`，按位置对齐：前 20 位 = Alpha20，其后 = 静态因子按 parquet 列序）。轨迹提取：`FactorRDLoop.load(<log>/__session__/<最后loop>/4_record)` 后读 `trace.hist[i][0].hypothesis/sub_tasks/sub_results/running_info` 与 `[1].decision/observations`。

---

*本文档基于 RD-Agent main 分支 release 1.0.0（2026-12）源码核对，行号随提交漂移，以类名/符号为准。*
