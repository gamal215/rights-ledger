# سجل الحقوق — Rights ledger

سجل علني يثبت ملكية جمال أيمن لأعماله: بصمة SHA-256 لكل ملف، وختم زمني من طرف ثالث مستقل.

A public record of authorship for the works of Gamal Ayman: a SHA-256 fingerprint for each file, and a timestamp from an independent third party.

## الملفات — Files in this repository

| ملف | ما هو |
|---|---|
| `ledger.json` | السجل الكامل، يقرأه البرنامج — the full record, machine-readable |
| `ledger.csv` | نفس السجل لبرنامج الجداول — the same record for a spreadsheet |
| `ledger.md` | نسخة مقروءة بعمودين عربي وإنجليزي — a readable bilingual version |
| `README.md` | هذه الصفحة — this page |

الملفات نفسها محفوظة عند صاحب العمل، وبصمة كل ملف هي SHA-256 المذكورة بجانبه في السجل.
The files themselves stay with the owner; each file's fingerprint is the SHA-256 recorded next to it in the ledger.

## الأختام — The timestamps

خُتم السجل بختم FreeTSA (RFC 3161) الموقّع رقمياً، وبنقش OpenTimestamps الذي يُسجَّل في كتلة بيتكوين. الأختام محفوظة عند صاحب العمل، وهذه بصمة كل نسخة مختومة والوقت الذي خُتمت فيه:

The ledger was stamped with a digitally signed FreeTSA token (RFC 3161) and an OpenTimestamps proof anchored in a Bitcoin block. The tokens are held by the owner; this is the fingerprint of each stamped copy and the moment it was stamped:

| نسخة السجل — ledger copy | SHA-256 | FreeTSA |
|---|---|---|
| 6 Dec 2026 (before the worksheet sets) | `55041e5c0e090a43472c903ff82f4099ceeb10198e7d510447100322db41223e` | 6 Dec 2026 14:36:21 GMT |
| 6 Dec 2026 — the copy in this repository | `08714e617a479f88ddfd6946469a2bfd5f32e144f07a92b7336bfd380611b430` | 6 Dec 2026 14:54:59 GMT |

الختم يثبت أن بصمة السجل كانت موجودة في ذلك الوقت؛ أي تعديل لاحق على السجل يجعل التحقق منه يفشل.
The token proves the ledger fingerprint existed at that moment; any later edit to that copy makes verification fail.

## ما في السجل — What the ledger covers

- سلسلة أفلام قصيرة عن تاريخ وأسطورة مصرية، ٩ حلقات (قيد الإنتاج) — a 9-episode short-film series on Egyptian history and myth, in production
- ثلاث أوراق منشورة على Zenodo، برقم DOI دائم — three papers published on Zenodo with permanent DOIs
- كتابان على Zenodo: رواية «ختم الغسق» وحكاياتها الجانبية، ببصمة كل ملف — two books on Zenodo, with a hash for every file
- قصص وفصول على Wattpad — stories and chapters on Wattpad
- مجموعات أوراق معلّم للصف الثالث والسادس، الترم الأول — teacher worksheet sets for grades 3 and 6, term 1
- مقالات منشورة عن الأعمال، بتواريخها وروابطها — published articles about the works, with dates and links

## الباحث — The author

جمال أيمن — Gamal Ayman
ORCID: https://orcid.org/0009-0009-6853-7174

© جمال أيمن
