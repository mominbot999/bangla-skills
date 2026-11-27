---
name: bd-invoice-quotation
description: Use when creating invoices, bills, cash memos, quotations, money receipts, challans or price lists for a business in Bangladesh — in Bangla, English or both — including amounts written in words (টাকা কথায়).
---

# Invoices & quotations for Bangladeshi businesses

Bangladeshi customers, banks and offices expect certain things on a bill: the amount in words, lakh/crore formatting, and the business's contact details. Missing these makes a document look unprofessional.

## Collect first (ask once for what's missing)

- Document type: ইনভয়েস / ক্যাশ মেমো / কোটেশন / মানি রিসিপ্ট / চালান
- Seller: business name, address, phone, (optional) trade licence no., BIN/VAT reg. no., logo
- Buyer: name, address, phone
- Items: description, quantity, unit, unit price
- Discount, delivery/transport charge, VAT (only if the user says it applies — never assume a rate), advance paid
- Language: Bangla, English, or bilingual
- Payment info: cash, bKash/Nagad merchant number, bank account name/branch (only what the user gives)

## Number rules — get these exactly right

- Group with lakh/crore: **12,34,567.00** — never 1,234,567.
- Currency: **৳** or **Tk.** — be consistent through the document.
- Calculate line totals, subtotal, discount, VAT, grand total and due **with code or explicit arithmetic**, never by eye. Show 2 decimals.
- **Amount in words** under the total, in the document's language:
  - Bangla: "কথায়: এক লক্ষ পঁচিশ হাজার টাকা মাত্র" (with paisa: "... টাকা পঞ্চাশ পয়সা মাত্র")
  - English: "In words: Taka One Lakh Twenty-Five Thousand Only"
  - Use the lakh/crore system in words too (লক্ষ/কোটি, Lakh/Crore), never million.
  - If the `bdkit` npm package is available, use `takaInWords()` and `formatTaka()`.
- Bangla documents: use Bangla digits (০-৯) consistently unless the user prefers English digits.

## Layout

1. Header: logo/business name, address, phone; document title and number (e.g. INV-2026-0042); date (dd/mm/yyyy, or ১৫ অগ্রহায়ণ ১৪৩৩ if the user wants the Bangla date too).
2. Bill to / Quotation for.
3. Item table: ক্রমিক | বিবরণ | পরিমাণ | একক | দর | মোট.
4. Totals block, right-aligned: উপমোট, ছাড়, ভ্যাট, ডেলিভারি, সর্বমোট, অগ্রিম, বাকি.
5. Amount in words.
6. For quotations: validity ("এই দর ১৫ দিন পর্যন্ত প্রযোজ্য"), delivery time, payment terms — only what the user states.
7. Signature lines: "ক্রেতার স্বাক্ষর" and "বিক্রেতার স্বাক্ষর / কর্তৃপক্ষ".
8. Footer: thank-you line ("আমাদের সাথে থাকার জন্য ধন্যবাদ").

## Output

Produce a printable document (A4, or A5 for cash memos). Before delivering, re-check: every line total, the grand total, and that the words match the number exactly.
