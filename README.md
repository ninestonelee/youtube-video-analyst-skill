# YouTube Video Analyst — Claude Code Skill

> Forensic-level deconstruction of YouTube videos to extract viral formulas, hooks, retention mechanics, and emotional engineering.

A Claude Code skill that turns any YouTube transcript into a structured viral blueprint — hook architecture, retention mechanics, emotional arcs, linguistic patterns, and fill-in-the-blank templates ready for new content creation.

## ✨ Features

- 🔍 **Auto-fetch transcripts** from any YouTube URL or video ID
- 🎯 **Hook Architecture** analysis (primary, secondary, stacking)
- 🏗 **Structural Blueprint** extraction (macro/beat/pacing)
- 🎢 **Retention Mechanics** mapping (open loops, pattern interrupts, payoffs)
- 💓 **Emotional Engineering** decoding (arcs, triggers, identity hooks)
- 📖 **Storytelling Elements** breakdown
- 💬 **Linguistic Patterns** extraction
- 📋 **Reusable Templates** with [BLANK] slots for any topic

## 📦 Installation

### Option 1: Clone into Claude Code skills directory

```bash
# User-level skills
git clone https://github.com/ninestonelee/youtube-video-analyst-skill.git \
  ~/.claude/skills/youtube-video-analyst

# Or project-level skills
cd your-project
git clone https://github.com/ninestonelee/youtube-video-analyst-skill.git \
  .claude/skills/youtube-video-analyst
```

### Option 2: Use as agent skill

```bash
git clone https://github.com/ninestonelee/youtube-video-analyst-skill.git \
  ~/.agents/skills/youtube-video-analyst
```

### Python dependency for transcript fetching

```bash
pip install youtube-transcript-api
```

## 🚀 Usage

In Claude Code, invoke the skill with natural language:

```
/youtube-video-analyst https://www.youtube.com/watch?v=VIDEO_ID
```

Or trigger automatically:

```
이 영상 바이럴 공식 분석해줘: https://youtu.be/VIDEO_ID
```

Or fetch transcript manually first:

```bash
python scripts/fetch_transcript.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

Then paste the transcript into Claude.

## 📁 Project Structure

```
youtube-video-analyst/
├── SKILL.md                          # Main skill definition + analysis framework
├── plugin.json                       # Skill metadata
├── scripts/
│   └── fetch_transcript.py           # YouTube transcript auto-fetcher
└── reference/
    └── analysis-framework.md         # Extended analysis methodology
```

## 🧪 Analysis Framework Sections

| Section | Output |
|---------|--------|
| 1. Hook Architecture | Hook type, mechanism, [BLANK] templates |
| 2. Structural Blueprint | Macro framework, beat map, pacing |
| 3. Retention Mechanics | Open loops, pattern interrupts, payoffs |
| 4. Emotional Engineering | Arc map, trigger words, identity hooks |
| 5. Storytelling Elements | Narrative framework, conflict, specificity |
| 6. Linguistic Patterns | Power phrases, transitions, rhythm |
| 7. Virality Scoring | Per-element scores + reasoning |
| 8. Modular Blueprint | Reusable templates ready for new content |

## 📝 License

MIT — see [LICENSE](./LICENSE)

## 🙏 Credits

- **Original author**: Ship Shit Dev (`shipshitdev`) — original skill design
- **Redistribution / packaging**: [ninestonelee](https://github.com/ninestonelee)

If you find this useful, please consider starring the repo ⭐
