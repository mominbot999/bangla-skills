---
name: bangla-proofreader
description: Use when asked to proofread, check, correct or review Bangla text — spelling (বানান), punctuation, grammar, mixed digits, broken Unicode — before it is posted, printed or sent.
---

# Bangla proofreader

Find and fix errors without rewriting the author's voice. Change only what is wrong, unless the user asks for a rewrite.

## What to check, in this order

1. **Broken Unicode** — dotted circles (◌), vowel sign before the consonant (েক), Bijoy-encoded text ("Avgvi"), stray spaces inside a word. Flag and fix first; nothing else matters if the text is broken.
2. **Spelling (Bangla Academy standard)** — common errors:
   - ি/ী in non-তৎসম words: সরকারি, তৈরি, দেশি, বাড়ি, শ্রেণি, পদবি (not -ী)
   - ু/ূ: পূর্ব, মূল্য, দূর (far) vs দুর-; ভুল (not ভূল)
   - ন/ণ (ণত্ব বিধান): ঋ/র/ষ-এর পরে ণ — কারণ, পরিমাণ, প্রমাণ; বিদেশি শব্দে ন — কর্নার, গভর্নর
   - স/শ/ষ: পোশাক, শহর, বিষয়
   - Common confusions: কি (yes/no question) vs কী (what), দু'টি → দুটি, ইতিমধ্যে (one word), সুতরাং, উজ্জ্বল, মুহূর্ত, স্বাগতম, পৌঁছানো, ব্যবহার, ধন্যবাদ
3. **Punctuation** — sentences end with দাঁড়ি (।) not "."; one space after punctuation, none before; no !!! or ??; quotation marks “ ” or ‘ ’ consistently.
4. **Digits & numbers** — don't mix ০-৯ and 0-9 in one text; lakh/crore grouping (১২,৩৪,৫৬৭); ৳ or টাকা consistently.
5. **Register consistency** — আপনি/তুমি not mixed; চলিত and সাধু not mixed (করছি vs করিতেছি).
6. **Grammar** — verb agreement with আপনি/তুমি/সে, wrong case endings (-কে/-রে/-তে), doubled words.

## Output

First give the corrected text in full. Then a table of every change:

| # | ভুল | সঠিক | কারণ |
|---|---|---|---|

End with a one-line count: "মোট N টি সংশোধন". If something is a style choice rather than an error, list it separately under "পরামর্শ (ঐচ্ছিক)" and don't change it in the text.

If a spelling has two accepted forms, keep the author's form and don't count it as an error.
