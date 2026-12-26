# docs_zh — RD-Agent 官方文档中文镜像

本目录是 [docs/](../docs/)（官方 Sphinx 文档）的**简体中文译本**，目录结构与原版一一对应（2026-12 基于 main 分支 release 1.0.0 翻译）。英文原版仍是权威来源；英文更新后请同步翻译本目录。

## 与原版的差异

- `conf.py` 的 `language` 改为 `zh_CN`，其余与 `docs/conf.py` 保持一致。
- `changelog.md` 不翻译（由 `make changelog` 从 git 提交自动生成，翻译会被覆盖）。
- `_static/` 为原样拷贝，供 `../_static/xxx` 图片引用使用。

## 构建

```bash
cd docs_zh
pip install -r requirements.txt   # sphinx + autodoc_pydantic（与 docs/requirements.txt 相同）
python -m sphinx -b html . _build -q
```

`autopydantic_settings` / `automodule` 指令会从仓库根目录导入 `rdagent` 包，因此需在安装了 `rdagent`（`pip install -e .`）的环境中构建。

## 维护三个 RST 坑（改中文文档必避）

1. **标题下划线按"显示宽度"校验，不是字符数**——每个汉字算 2。纯中文标题的下划线长度要 ≥ 标题显示宽度，否则 docutils 报 "Title underline too short"。建议下划线宁长勿短。
2. **含中文的表格不能用 simple/grid 表格**——中文单元格双宽度会撑破列对齐报 "Malformed table"。改用 `.. list-table::`。纯 ASCII 内容的表格（如 Data Split 框图）可以保留原样。
3. **行内反引号闭合后不能紧跟 `(`**——`` `CAR`(中文) `` 会报 "start-string without end-string"，闭合反引号后要加空格。

## 翻译风格约定（与 qlib 项目 docs_zh 一致）

- 量化/技术概念全译：因子、模型、回测、假设、智能体（agent）、副驾驶（copilot）、场景（scenario）、工作区（workspace）。
- 保留英文：类名/函数名、模块路径、环境变量名、CLI 命令、YAML 字段名、BibTeX。
- 代码块只译 `#` 注释；`.env` 值、URL、路径原样保留。
