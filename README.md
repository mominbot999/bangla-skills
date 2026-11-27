# bangla-skills 🇧🇩

**Agent Skills that make AI assistants actually good at Bangla and Bangladeshi business work.**
Claude, Codex এবং অন্য এজেন্টদের জন্য স্কিল — যাতে বাংলা লেখা অনুবাদের মতো না শোনায়, আর বাংলাদেশের ব্যবসার কাজ ঠিকঠাক হয়।

| Skill | What it does |
| --- | --- |
| [`bangla-natural-writing`](skills/bangla-natural-writing/SKILL.md) | Bangla that sounds like a fluent Bangladeshi wrote it — no translated-from-English tells, correct register, punctuation and spelling |
| [`bd-facebook-ad-copy`](skills/bd-facebook-ad-copy/SKILL.md) | Facebook/Instagram ad copy for Bangladeshi buyers: hook → proof → offer → one CTA, three A/B variants, policy-safe |
| [`bd-invoice-quotation`](skills/bd-invoice-quotation/SKILL.md) | Invoices, cash memos, quotations with lakh/crore formatting and amount in words (টাকা কথায়) |
| [`bangla-design-text`](skills/bangla-design-text/SKILL.md) | Bangla in posters, web pages and PDFs: Unicode vs Bijoy, fonts, broken যুক্তবর্ণ checks, typography |
| [`bangla-proofreader`](skills/bangla-proofreader/SKILL.md) | Proofread Bangla: বানান (Bangla Academy), punctuation, digits, register — corrected text plus a table of every change |
| [`bangla-reels-script`](skills/bangla-reels-script/SKILL.md) | Reels/Shorts/TikTok scripts in Bangla: 2-second hook, shot-by-shot table, on-screen text, caption, alternative hooks |
| [`bangla-seo-article`](skills/bangla-seo-article/SKILL.md) | Bangla articles that rank: Bangla + English + Banglish keywords, title/meta/slug, FAQ, tables |
| [`bd-inbox-reply`](skills/bd-inbox-reply/SKILL.md) | Facebook page inbox & comment replies: "দাম কত?", COD, delivery, complaints, saved-reply packs |

## Install

**Claude Code:** copy a skill folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

```bash
git clone https://github.com/mominbot999/bangla-skills.git
cp -r bangla-skills/skills/* ~/.claude/skills/
```

**Claude.ai:** zip a skill folder and upload it under Settings → Capabilities → Skills.

## Contributing

Add a skill for a Bangladeshi workflow you know well (e.g. NID-based form filling guidance, Bangla SEO, bKash merchant FAQs, government letter writing / সরকারি চিঠি). One folder per skill, with a `SKILL.md`. বাংলায় বা ইংরেজিতে PR দিন।

Related libraries: [bdkit](https://github.com/mominbot999/bdkit), [bangla-normalize](https://github.com/mominbot999/bangla-normalize), [banglish-slug](https://github.com/mominbot999/banglish-slug).

## License

MIT © Momin
