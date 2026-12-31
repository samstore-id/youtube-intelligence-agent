# YouTube Intelligence Agent

A modular Claude Skill for YouTube research, trend discovery, channel and video analysis, content creation, SEO, thumbnail strategy, publishing plans, and performance analysis.

## What this repository contains

- `youtube-intelligence-agent/skill.md` — the Claude Skill entry point.
- `youtube-intelligence-agent/references/` — specialist playbooks loaded when relevant.
- `youtube-intelligence-agent/scripts/youtube_research.py` — optional YouTube Data API v3 research helper.

## Install in Claude.ai

1. Download `youtube-intelligence-agent-skill.zip` from the repository release or build it locally using the instructions below.
2. In Claude, open **Customize → Skills** (or **Plugins → Add → Upload plugin**, depending on the current interface).
3. Upload the ZIP file and enable the skill.
4. Ensure **Code execution and file creation** is enabled if Claude asks for it.

The ZIP must contain the skill folder at its root, with `youtube-intelligence-agent/skill.md` inside.


## Daily cloud research with GitHub Actions

The repository includes `.github/workflows/daily-youtube-research.yml`. After setup, it runs daily at 08:00 Jakarta time (01:00 UTC) and can also be started manually from the Actions tab.

To enable it:
1. Open the repository on GitHub.
2. Go to **Settings → Secrets and variables → Actions → New repository secret**.
3. Set the name to `YOUTUBE_API_KEY` and paste your Google API key as the secret value.
4. Open **Actions** and enable workflows if GitHub asks.
5. Open **Daily YouTube Intelligence Research** and choose **Run workflow** for the first test.
6. After a successful run, reports appear in the `research/YYYY-MM-DD/` folder.

The starter workflow runs four searches per day. Search API quota is limited, so avoid adding many more queries without checking your Google Cloud quota. Public repository scheduled workflows can be automatically disabled after 60 days without repository activity; check the Actions tab periodically.

## Optional YouTube Data API setup

The Skill can use Claude's available web research without an API key. For structured public metadata, optionally configure the helper:

1. Create a project in Google Cloud Console.
2. Enable YouTube Data API v3.
3. Create an API key and restrict it to YouTube Data API v3 where practical.
4. Set the environment variable `YOUTUBE_API_KEY`. Never commit the key.

Example:

```bash
export YOUTUBE_API_KEY="YOUR_KEY"
python youtube-intelligence-agent/scripts/youtube_research.py search \
  --query "gaming news" --max-results 10
```

Windows PowerShell:

```powershell
$env:YOUTUBE_API_KEY="YOUR_KEY"
python .\youtube-intelligence-agent\scripts\youtube_research.py search --query "gaming news"
```

The helper uses only Python's standard library. See `scripts/requirements.txt`.

## Build the Claude upload ZIP

From the repository root:

```bash
python -m zipfile -c youtube-intelligence-agent-skill.zip youtube-intelligence-agent
```

Upload `youtube-intelligence-agent-skill.zip` to Claude.ai. Do not upload the entire GitHub repository ZIP if it contains unrelated root files.

## Suggested test prompts

- "Find emerging YouTube trends in mobile gaming in Indonesia and cite the videos."
- "Compare these three YouTube channels and identify content gaps."
- "Analyze these video titles and propose stronger alternatives without clickbait."
- "Create a 4-week YouTube content calendar for a gaming channel."
- "Turn this topic into a 10-minute video script with a strong opening hook."
- "Analyze this CSV export of my YouTube Studio analytics."

## Accuracy and limitations

- Public YouTube metadata is not the same as private YouTube Studio analytics.
- Views and engagement are time-sensitive snapshots.
- Search results are not a complete or unbiased sample of YouTube.
- The YouTube API does not provide a general-purpose endpoint for downloading arbitrary video transcripts.
- Do not scrape, bypass access controls, or claim data was retrieved when it was not.
- Follow YouTube terms, copyright rules, privacy requirements, and applicable laws.

## License

MIT. See `LICENSE`.
