---
name: bangla-design-text
description: Use when putting Bangla text into a design, web page, poster, banner, social media graphic, slide, PDF or print file — choosing Bangla fonts, fixing broken যুক্তবর্ণ/কার rendering, Bijoy vs Unicode text, and Bangla typography.
---

# Bangla text in designs

Bangla text breaks in designs more often than any other part: conjuncts split apart (ক্ ষ instead of ক্ষ), vowel signs land in the wrong place (েক instead of কে), or the font silently falls back. Check every design for these problems.

## 1. Use Unicode, never Bijoy/ANSI text

Text copied from old Bijoy (SutonnyMJ etc.) documents looks like garbage outside that font (e.g. "Avgvi †mvbvi evsjv"). If the user gives such text, say so and convert it to Unicode (or ask for the Unicode version) before designing. Never design with Bijoy-encoded text for web or social media.

## 2. Fonts that render Bangla correctly

Prefer fonts with proper OpenType shaping for Bangla:

- **Web / UI:** Noto Sans Bengali, Noto Serif Bengali, Hind Siliguri, Baloo Da 2, Tiro Bangla, Anek Bangla (all on Google Fonts)
- **Print / traditional look:** Kalpurush, SolaimanLipi, Nikosh (Unicode versions)
- **Headlines / bold display:** Baloo Da 2, Anek Bangla (heavy weights), Galada (decorative, short text only)

Always set a Bangla font explicitly. In CSS: `font-family: "Hind Siliguri", "Noto Sans Bengali", sans-serif;` and load it. Add `lang="bn"` on Bangla elements.

## 3. Rendering checks (look at the output!)

After producing a design, render it (screenshot/PDF/image) and inspect the Bangla:

- Conjuncts joined: ক্ষ, ন্ত, স্ত্র, ঙ্গ, ক্র, র্ক (রেফ above)
- Pre-base vowels before the consonant visually: কি, কে, কৈ
- Split vowels correct: কো, কৌ
- No dotted circles (◌) — that means a broken character sequence
- য় ড় ঢ় not showing a separate dot

Tools without complex text shaping (some canvas libraries, old PDF generators, basic image libraries) break Bangla. Prefer HTML/CSS → browser rendering, or libraries with HarfBuzz/text shaping support. If you must use a tool without shaping, warn the user.

## 4. Typography rules

- Bangla needs more line height than Latin: **1.6–1.8** for body text.
- Bangla looks smaller than Latin at the same size: set Bangla about **10–15% larger** when mixed with English.
- Don't use ALL CAPS styling, letter-spacing or italic on Bangla — Bangla has no case, letter-spacing breaks the মাত্রা (top line), and fake italics look broken.
- Keep the মাত্রা (headline stroke) intact: avoid fonts or effects (outlines, heavy distortion) that cut through it.
- Use দাঁড়ি (।) at sentence ends, ৳ for taka.
- Use Bangla digits (০-৯) in Bangla designs unless the brand prefers English digits; never mix both in one design.
- Don't break a line in the middle of a যুক্তবর্ণ or between a word and its কার.

## 5. Text content

Keep poster/banner Bangla short and spoken (follow `bangla-natural-writing` if available). Proofread spelling with Bangla Academy standards (শ্রেণি, সরকারি, বাড়ি).
