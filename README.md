# Python 数据分析 10 天学习路径

这是一个以练习为主的 Python 数据分析仓库，内容从环境检查、基础语法逐步推进到 Pandas 数据清洗、Excel 报告、可视化和综合项目。示例数据为学习用途，不代表真实业务数据。

## 学习路线

| 天数 | 主题 | 主脚本 |
| --- | --- | --- |
| Day 01 | Python 与数据分析环境检查 | `day01_environment.py` |
| Day 02 | 基础计算 | `day02_calculate.py` |
| Day 03 | 条件与循环 | `day03_control.py` |
| Day 04 | 常用数据结构 | `day04_sturcture.py` |
| Day 05 | CSV 与 Pandas 入门 | `day05_pandas_csv.py` |
| Day 06 | 数据清洗与异常数据分离 | `day06_pandas_clean.py` |
| Day 07 | Excel 读写 | `day07_excel.py` |
| Day 08 | 汇总分析与表格格式化 | `day08_analysis.py` |
| Day 09 | Matplotlib 可视化 | `day09_visualization.py` |
| Day 10 | 综合分析报告 | `day10_project.py` |

`学习日志/` 保存每日截图、笔记和阶段性产物；根目录脚本是各主题的主要运行入口。`学习数据/` 保存输入数据，`输出结果/` 保存示例输出。

## 环境要求

- Python 3.10 或更高版本
- 第三方依赖见 `requirements.txt`

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
```

## 使用方法

请在仓库根目录运行脚本，确保相对路径能正确找到 `学习数据/`：

```bash
python day01_environment.py
python day05_pandas_csv.py
python day10_project.py
```

综合项目读取 `学习数据/training_data.xlsx`，并向 `输出结果/` 写入 Excel 报告和图表。重复运行前请确认现有结果是否需要备份。

## 仓库结构

```text
.
├── day01_environment.py ... day10_project.py  # 主练习脚本
├── 学习数据/                                  # 示例输入
├── 学习日志/                                  # 每日记录与阶段性产物
├── 输出结果/                                  # 汇总示例输出
├── requirements.txt
└── README.md
```

## 自检

```bash
python -m compileall -q .
```

GitHub Actions 会在每次推送和 Pull Request 时运行语法检查。

## 数据与隐私

提交新数据前应确认其可以公开，并移除姓名、联系方式、账号等敏感字段。较大的原始数据不应直接提交到 Git；可使用 Git LFS、发布页或外部数据源，并在 README 中记录获取方式与校验值。

## 维护方式

- 根目录只保留可运行的主版本；过程截图和笔记放入对应的 `学习日志/dayXX/`。
- 相同数据和生成结果只保留一个权威副本，其他位置使用 README 链接说明。
- 新增依赖时同步更新 `requirements.txt`。
- 缓存、Office 临时文件、系统文件和 IDE 配置由 `.gitignore` 排除。
- 详细分支、提交和审查约定见 `CONTRIBUTING.md`。

## 许可证

当前仓库尚未声明开源许可证。除非仓库所有者另行授权，否则默认保留全部权利；如需开放复用，请选择并添加合适的 `LICENSE`。
