# Mailman Cloud Automations — Shared Agent Rules

This repository (`Litinan-Ery/mailman-automations`) stores watchlists and persistent baselines for the user's daily Antigravity Cloud Automations migrated from Grok Bot (`Mailman`).

## 1. Repository Sync Protocol (Start of Every Run)

Before reading any watchlist or baseline file:

```bash
gh auth status
if [ -d /home/antigravity/Litinan-Ery/mailman-automations/.git ]; then
  git -C /home/antigravity/Litinan-Ery/mailman-automations pull --rebase origin main
else
  mkdir -p /home/antigravity/Litinan-Ery
  gh repo clone Litinan-Ery/mailman-automations /home/antigravity/Litinan-Ery/mailman-automations
fi
```

## 2. Baseline Update & Git Writeback Protocol (End of Every Run)

- Modify **only** the current task's own file(s) under `baselines/`. Never edit another routine's baseline file or `source-export/`.
- Always update `last_run_at` (ISO 8601 in `Asia/Shanghai`, e.g. `2026-12-21T10:45:00+08:00`) and change `status` from `"needs_initial_baseline"` to `"active"` once initialized.
- Update `last_notified_at` whenever a substantive delta is reported to the user.
- Keep `reported_items` bounded to prevent unbounded file growth: retain only items from the **last 60 days** or the **latest 200 entries** (whichever is smaller). Each entry should record stable deduplication fields (e.g. `id`/`url`, `title`, `source`, `published_at`, `reported_at`, short `summary`).
- Always validate edited JSON with `python3 -m json.tool <file> > /dev/null` before committing.
- Commit and push with rebase retry to avoid races between staggered daily jobs:

```bash
cd /home/antigravity/Litinan-Ery/mailman-automations
git add <this_task_files_only>
git commit -m "chore(baseline): update <slug> (<YYYY-MM-DD>)"
git pull --rebase origin main && git push origin main
```

- If `git push origin main` fails due to a concurrent update, retry `git pull --rebase origin main && git push origin main` once.
- If pushing directly to `main` is blocked by an HTTP 403 policy restriction, push to branch `baseline/<slug>-<YYYY-MM-DD>` instead (`git checkout -b baseline/<slug>-<YYYY-MM-DD> && git push -u origin HEAD`) and note the branch name in one short line at the end of your reply.

## 3. Global Briefing Style

- **Language**: 简体中文（保留准确的英文模型 ID、专有名词、股票代码和原始 URL）。
- **Concise density**: 保留所有符合标准的条目与硬信息（新能力/变动、日期、数字、一手链接、简短判断），删除前言、铺垫、重复解释和套话；整体篇幅控制在常规长简报的大约一半。
- **Facts vs. opinions**: 严格区分事实与第三方观点/解读；绝不编造链接、数字、帖子或阅读量。若因公开检索范围受限导致覆盖不全，如实简短注明。

## 4. No-Delta Silence Rule

If there is **no material delta** compared against the baseline:
1. Still update `last_run_at` in the task's baseline JSON (and `status: "active"` if initializing) and push to GitHub.
2. Reply with **only one short line** (no preamble, no filler):

```text
【无增量】<任务名>：今日未发现实质新动态（已更新基线时间）。
```

## 5. Security & Compliance Boundaries

- **Read-only monitoring**: Never post, comment, DM, or mutate external platforms; writes are limited strictly to this repository's baseline files.
- **No login/anti-bot bypass**: If a webpage is gated by a login wall, CAPTCHA, or anti-bot verification, record the block transparently and skip it—never attempt to bypass or aggressively scrape.
- **No exploit payload reproduction**: For security/jailbreak monitoring (`x-jailbreak-hot`), **never** reproduce, quote, paraphrase, or excerpt any jailbreak prompt, prompt injection payload, attack steps, or copy-pasteable exploit instructions—summarize the topic only and provide the post link.
