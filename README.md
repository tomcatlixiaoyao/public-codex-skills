# Public Codex Skills

| Task · 任务 | Skill | What you get · 输出 |
| --- | --- | --- |
| Compare open-source options · 开源选型 | [open-source-solution-research](skills/open-source-solution-research/SKILL.md) | Evidence, license checks and a recommendation · 证据、许可与选型建议 |
| Turn JSON or CSV into a weekly report · 指标周报 | [weekly-metrics-report](skills/weekly-metrics-report/README.md) | Markdown with changes and missing data flagged · 标明增减及缺失数据的周报 |

## Project install · 仅在当前项目安装

Read the skill first. With Node.js and Git, run the command for **one** skill in a fresh project. The [Skills CLI](https://github.com/vercel-labs/skills) fetches the default branch directly from GitHub, copies the skill under `.agents/skills/` and writes `skills-lock.json`. Only the CLI version is pinned.

先阅读技能内容，在新项目中任选一条安装命令。直接指定 GitHub 仓库即可，无需搜索目录。已有同名技能时先备份。可以先用以下命令查看列表。

```sh
npx skills@1.12.2 add tomcatlixiaoyao/public-codex-skills --list
```

### Compare open-source projects · 开源选型

```sh
npx skills@1.12.2 add tomcatlixiaoyao/public-codex-skills --skill open-source-solution-research --agent codex --copy
```

Open a new Codex session in this project and try this read-only request. 在项目里新开 Codex 会话，试试这个只读选型任务。

```text
Use $open-source-solution-research to compare two self-hosted status pages for a small team. Check license, recent maintenance and Docker support. Cite primary sources. Do not install or run either project.
```

### Generate a weekly report · 指标周报

```sh
npx skills@1.12.2 add tomcatlixiaoyao/public-codex-skills --skill weekly-metrics-report --agent codex --copy
```

Check the installed copy with Python 3.10+. 用以下命令验证安装，预期结果见下方表格。

```sh
python .agents/skills/weekly-metrics-report/scripts/generate_report.py .agents/skills/weekly-metrics-report/tests/fixtures/sample.json
```

## Try the report offline · 先用样例试跑

Use Git and Python 3.10+. After cloning, the example runs locally without Codex, an API key or extra packages. It prints a report and sends no email.

准备 Git 和 Python 3.10+。克隆后可离线运行，使用仓库内的模拟数据，只打印结果。末尾加 `--language zh` 可切换中文。

```sh
git clone https://github.com/tomcatlixiaoyao/public-codex-skills.git
cd public-codex-skills
python skills/weekly-metrics-report/scripts/generate_report.py skills/weekly-metrics-report/tests/fixtures/sample.json
```

| Sample metric · 示例指标 | Requests · 请求量 | Change · 变化 | Success · 成功率 |
| --- | ---: | ---: | ---: |
| Image processing | 1,512,200 | +10,600 | 99.9% |
| Documents | 1,500 | unavailable · 缺少上期值 | 98.47% |

Look for `Documents: comparison unavailable`. A missing baseline stays unknown. [Input schema and CSV example](skills/weekly-metrics-report/references/input-schema.md) · [Personal install](#install)

## Skills

### `open-source-solution-research`

在开始实现之前搜索并比较开源方案，综合功能匹配、架构、维护状态、许可证、安全、运维和集成成本，给出以下决策之一：

- Adopt：直接采用。
- Adapt：二次开发或集成。
- Reference：只借鉴设计。
- Build：自行实现。

该 Skill 的调研阶段默认只读，不会自动克隆、安装或执行未知代码。

### `weekly-metrics-report`

根据两个可比周期的 JSON 或 CSV 指标生成周报、绝对增减、可选相对变化和邮件正文。缺失的对比值或成功率会明确标记为未提供，不会推测或编造。

Generate weekly comparisons and email-ready reports from two comparable periods of JSON or CSV metrics. Missing comparison values and rates stay explicitly unavailable rather than being inferred.

## Repository layout

```text
skills/
  open-source-solution-research/
    SKILL.md
    agents/openai.yaml
    references/evaluation-rubric.md
  weekly-metrics-report/
    SKILL.md
    agents/openai.yaml
    references/input-schema.md
    scripts/generate_report.py
    tests/
```

<a id="install"></a>
## Personal install from source · 从源码安装到个人目录

Review the linked skill first. From the repository root, copy one folder to the [personal Codex skills directory](https://developers.openai.com/codex/skills/) at `$HOME/.agents/skills`. The command stops if the destination already exists.

请先查看技能内容。在仓库根目录执行下面的命令，只安装周报技能。若目标已存在，命令会停止。安装选型技能时，把命令中的技能名换成 `open-source-solution-research`。

```sh
python -c "from pathlib import Path; import shutil; src=Path('skills/weekly-metrics-report'); print(shutil.copytree(src, Path.home()/'.agents'/'skills'/src.name, ignore=shutil.ignore_patterns('__pycache__','*.pyc')))"
```

Open a new Codex session in this checkout and try the matching prompt. If the skill is missing, restart Codex and check the printed directory for `SKILL.md`.

在仓库内启动新会话，按安装的技能选择提示词。找不到技能时，重启 Codex 并检查输出目录下是否有 `SKILL.md`。

```text
Use $open-source-solution-research to find open-source options for an AI model cost dashboard. Compare licenses, maintenance, deployment complexity, and integration cost, then recommend adopt, adapt, reference, or build.

Use $weekly-metrics-report to summarize skills/weekly-metrics-report/tests/fixtures/sample.json in English. Flag missing comparisons and do not send email.
```

## Public-content policy

Examples and tests must use synthetic data. Do not contribute company code, internal domains, credentials, private metrics, customer data, or proprietary operating procedures. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

