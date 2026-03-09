# ⚡ Smart Summarizer

> Summarize anything in seconds. Articles, YouTube videos, PDFs, meeting transcripts, books — paste a link or text and get the key points instantly.

[![ClawHub](https://img.shields.io/badge/ClawHub-smart--summarizer-blue)](https://clawhub.com/skills/smart-summarizer)
[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-green)](LICENSE)

---

## 🤔 Why This Exists

You have 47 browser tabs open. Your inbox is full of "important reads". That 60-minute podcast episode has one good insight buried in it.

**Smart Summarizer cuts through the noise.** Give it anything — a link, a wall of text, a transcript — and get back the essential information in seconds.

No more reading 2,000 words to find the one paragraph that matters.

---

## ✨ What It Can Summarize

| Source | What to provide |
|--------|----------------|
| 📰 Web article | Paste the URL |
| 🎥 YouTube video | Paste the YouTube URL |
| 📄 PDF / document | Paste the text content |
| 🗒 Meeting transcript | Paste the transcript |
| 📧 Long email | Paste the email body |
| 📚 Book chapter | Paste the excerpt |
| 💬 Any text | Just paste it |

---

## 🚀 Quick Start

### Install

```bash
clawhub install smart-summarizer
```

### Use immediately

```
Summarize: https://example.com/some-long-article
```

That's it. No setup, no API keys.

---

## 📋 Summary Modes

### ⚡ Quick (3 bullets)
*Best for: news articles, emails, short posts*

```
Quick summary: [URL or text]
```

Returns 3 bullet points. Perfect for mobile.

---

### 📋 Standard (structured)
*Best for: blog posts, reports, research papers*

```
Summarize: [URL or text]
```

Returns:
- **TL;DR** — the whole thing in one sentence
- **Key Points** — 5 most important takeaways
- **Bottom Line** — what you should do with this information

---

### 📊 Deep Analysis
*Best for: long reports, academic papers, books*

```
Deep summary: [URL or text]
```

Returns:
- Executive summary
- Main arguments with supporting evidence
- Limitations or counterarguments
- Actionable insights
- Recommended next steps

---

### 📝 Meeting Notes
*Best for: call transcripts, meeting recordings*

```
Meeting notes: [transcript]
```

Returns:
- Context and attendees
- Decisions made
- **Action items** (with owners if mentioned)
- Open questions / follow-ups

---

## 🌍 Any Language

Summarize content in one language and get the summary in another:

```
Summarize in Chinese: https://english-article.com/...
用中文总结：[paste English report]
Summarize in English: [paste Chinese article]
```

Supports English, Chinese, Japanese, Korean, Spanish, French, German, and more.

---

## 💬 Example Outputs

### Web Article

**Input:**
```
Quick summary: https://techcrunch.com/some-ai-article
```

**Output:**
```
⚡ Quick Summary

• OpenAI's new model achieves 94% accuracy on medical diagnosis benchmarks
• The model was trained on 10 million anonymized patient records
• FDA approval is expected Q3 2024; 3 hospital systems already piloting it
```

---

### YouTube Video

**Input:**
```
Summarize: https://youtube.com/watch?v=xxxxx
(60-min podcast on startup fundraising)
```

**Output:**
```
📋 Summary

TL;DR: Most startups fail at fundraising because they pitch too early and 
to the wrong investors — timing and warm intros matter more than the deck.

Key Points:
• Raise when you have 6 months runway left, not when you're desperate
• 73% of successful seed rounds come from warm introductions
• YC partners reject 97% of cold applications; network is everything  
• The best pitch deck is 10 slides max: problem, solution, traction, ask
• Follow-up within 24 hours of a meeting — most founders wait a week

Bottom Line: Focus the next 90 days on building relationships with 
investors before you need money. Your pitch deck is the last thing that matters.
```

---

### Meeting Transcript

**Input:**
```
Meeting notes:
[paste 3,000-word team meeting transcript]
```

**Output:**
```
📝 Meeting Notes — Product Sync
Date: March 9, 2024 | Attendees: Sarah, Mike, David, Lisa

Decisions Made:
✅ Launch date moved to April 15th (not March 30th)
✅ Drop the analytics dashboard from v1.0 scope
✅ Hire 2 additional engineers by end of March

Action Items:
→ Sarah: Update roadmap in Notion by Friday
→ Mike: Schedule interviews with 5 candidates this week
→ David: Write spec for API rate limiting by Monday
→ Lisa: Customer interviews with 10 beta users before April 1st

Open Questions:
❓ Pricing model still TBD — decision needed by March 20th
❓ EU data compliance review not started — potential blocker
```

---

## 💡 Power Tips

**Chain summaries for research:**
```
Deep summary: [research paper URL]
Now extract just the methodology section
What are the main criticisms of this approach?
```

**Compare multiple sources:**
```
Summarize these 3 articles on AI regulation and tell me where they agree/disagree:
[URL 1]
[URL 2]  
[URL 3]
```

**Save to workspace:**
```
Summarize this article and save the summary to my workspace as summary-2024-03-09.md
[URL]
```

---

## 🛠 Requirements

- [OpenClaw](https://openclaw.ai) installed
- No API keys required
- Works with any public URL (no login-required pages)
- For paywalled content: paste the text directly

---

## 📁 File Structure

```
smart-summarizer/
├── SKILL.md    # Core skill instructions for OpenClaw
└── README.md   # This file
```

---

## 🤝 Contributing

Ideas for improvement:
- Support for audio file transcription
- Better handling of paywalled sites
- Custom summary templates

PRs and Issues welcome!

---

## 📄 License

MIT-0 — Free to use, modify, and distribute. No attribution required.

---

*Stop reading everything. Start understanding everything. ⚡*
