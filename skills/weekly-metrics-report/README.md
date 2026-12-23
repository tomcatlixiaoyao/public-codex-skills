# Weekly metrics report · 指标周报

Compare two periods of JSON or CSV data and draft a Markdown report. The local Python script prints the result without sending email or calling an API.

用两期 JSON 或 CSV 指标生成周报。下面的模拟数据中，文档处理量缺少上期值，报告会明确标记，避免把 1,500 次请求误报成新增量。

[Skill instructions](SKILL.md) · [Input formats](references/input-schema.md) · [Sample JSON](tests/fixtures/sample.json) · [All skills](../../README.md)

## Sample result · 示例结果

| Service | Previous week | Current week | Change | Success rate |
| --- | ---: | ---: | ---: | ---: |
| Image processing | 1,501,600 | 1,512,200 | +10,600 | 99.9% |
| Documents | unavailable | 1,500 | unavailable | 98.47% |

The example compares August 24–30, 2026 with August 17–23. The script displays thousands as `k`. Look for `Documents: comparison unavailable` in the data notes.

## Run locally · 本地试跑

Use Git and Python 3.10+ in a new folder. No Codex installation or API key is needed. 克隆后可离线运行，最后一行加 `--language zh` 可切换为中文。

```sh
git clone https://github.com/tomcatlixiaoyao/public-codex-skills.git
cd public-codex-skills/skills/weekly-metrics-report
python scripts/generate_report.py tests/fixtures/sample.json
```

To try your own data, replace the sample path with a UTF-8 file matching the [schema](references/input-schema.md). Check that both periods use the same metric definitions and cover the same number of days.

## Install for Codex · 在项目中安装

Review [SKILL.md](SKILL.md) and the [script](scripts/generate_report.py) first. Run this from a fresh project with Node.js and Git. It writes to `.agents/skills/` and creates or updates `skills-lock.json`.

请先阅读技能和脚本，在目标项目根目录运行。若已有同名技能，请先备份。

```sh
npx skills@1.12.2 add tomcatlixiaoyao/public-codex-skills --skill weekly-metrics-report --agent codex --copy
```

Start a new Codex session in that project and try the sample. 在该项目中新开 Codex 会话，先用模拟数据试跑。

```text
Use $weekly-metrics-report with .agents/skills/weekly-metrics-report/tests/fixtures/sample.json.
Draft a weekly update in English. Flag missing baselines and do not send email.
```
