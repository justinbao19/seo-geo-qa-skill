# seo-geo-qa

SEO content QA skill for Claude Code. Runs automated checks on article drafts before publishing — link verification, SERP gap analysis, source quality tiering, and FAQ detection.

## What it checks

- **Links**: liveness, redirects, dead links, source quality (TIER-A through TIER-D)
- **SERP gap**: compares your article against top competitor pages for the keyword
- **Structure**: FAQ count, word count, internal/external link counts
- **Output**: Markdown + JSON reports with PASS/FAIL verdict

## Requirements

- Python 3.10+
- `curl` in PATH
- Network access to `r.jina.ai` (used as fallback for anti-bot bypass on SERP and competitor pages)
- No pip dependencies — standard library only

## Quick start

```bash
python3 scripts/seo_qa_runner.py path/to/article.md --keyword "best email apps 2026"
```

With a config file for project defaults (site domain, report dir, QA thresholds):

```bash
python3 scripts/seo_qa_runner.py path/to/article.md --keyword "best email apps 2026" --config seo-qa-config.json
```

See `references/configuration.md` for config options and `SKILL.md` for the full workflow.

## Pairing

Works as the QA phase for [blog-writing](https://github.com/justinbao19/blog-writing-skill).
