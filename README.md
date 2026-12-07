# سجل الحقوق — Rights ledger

سجل عام لأعمال **جمال أيمن**. لكل عمل بصمة رقمية (SHA-256) وختم زمني من جهة مستقلة، وبعضها مربوط بكتلة بيتكوين. الغرض أن يستطيع أي شخص التأكد بنفسه، دون أن يثق بنا في أي خطوة.
A public record of works by **Gamal Ayman**. Each work carries a digital fingerprint (SHA-256) and a time stamp from an independent authority, some anchored to a Bitcoin block. The point is that anyone can check for themselves, without trusting us at any step.

## ما الذي يثبته هذا المستودع — What this repository proves

**١. البصمة تثبت أن الملف بعينه كان موجوداً ولم يتغير.**
SHA-256 بصمة تُحسب من محتوى الملف. أي تغيير، ولو حرف واحد، يعطي بصمة مختلفة تماماً. فإذا أعطاك المؤلف ملفاً وأعطتك بصمته بصمةً مطابقة لسطر في هذا السجل، فالملف الذي بين يديك هو نفسه الذي كان موجوداً في ذلك التاريخ.
**1. The fingerprint proves that this exact file existed and was unchanged.** SHA-256 is computed from the file's content; any change, even one character, produces a completely different hash. If the author gives you a file whose hash matches a line in this ledger, the file in your hands is the one that existed at that date.

**٢. الختم الزمني يثبت أن البصمة كانت موجودة في وقت معيّن.**
الختم يوقّعه مزوّد توقيت مستقل (DigiCert، وسابقاً FreeTSA) وفق معيار RFC 3161. لا نستطيع نحن ولا المؤلف تغيير التاريخ بعد التوقيع.
**2. The time stamp proves that the hash existed at a specific moment.** It is signed by an independent time-stamping authority (DigiCert, earlier FreeTSA) under RFC 3161. Neither we nor the author can change the date after signing.

**٣. البيتكوين يجعل التحقق مستقلاً عن أي جهة.**
ملفات `‎.json.ots` تسجّل البصمة في كتل بيتكوين. من يتحقق منها لا يحتاج أن يثق بـ DigiCert ولا بنا.
**3. Bitcoin makes the check independent of any authority.** The `.json.ots` files record the hash in Bitcoin blocks. Verifying them requires trusting neither DigiCert nor us.

## ما الذي لا يثبته — What it does not prove

- **لا يثبت أن العمل جيد أو أصلي.** يثبت الوجود والتاريخ، لا القيمة ولا الابتكار.
  It does not prove the work is good or original. It proves existence and date, not value or inventiveness.
- **لا يثبت من كتبه.** السجل يقول إن جمال أيمن هو المؤلف؛ البصمة تثبت وجود الملف، لا هوية من أنشأه.
  It does not prove who wrote it. The ledger states Gamal Ayman as author; the hash proves the file existed, not who made it.
- **لا يثبت أن الفكرة محمية.** لا قانون في العالم يحمي فكرة مجردة، بل يحمي التعبير عنها.
  It does not protect an idea. No law protects an abstract idea; it protects the expression of it.
- **لا يقوم مقام التسجيل الرسمي.** التسجيل لدى الجهاز المصري للملكية الفكرية يمنح شهادة من الدولة؛ هذا المستودع دليل رقمي، لا شهادة.
  It is not formal registration. Registration with Egypt's Intellectual Property Authority issues a state certificate; this repository is digital evidence, not a certificate.

## الأعمال المختومة — Sealed works

بعض المدخلات مختومة: بصمة وحجم وتاريخ فقط، بلا عنوان ولا وصف ولا مقتطف. السبب أن صاحب العمل لم ينشره بعد، ولا نريد أن يكشف السجل العام ما لم يقرر هو كشفه. الدليل يبقى كاملاً: يوم ينشر الملف، من يجد بصمته مطابقة يعرف أنه كان موجوداً في التاريخ المسجّل.
Some entries are sealed: hash, size and date only, with no title, description or excerpt. The owner has not published those works yet, and a public record should not reveal what he has chosen not to reveal. The proof is unaffected: when he does publish the file, anyone can match its hash and see that it existed at the recorded date.

## كيف تتحقق — How to verify

الخطوات كاملة بأوامر جاهزة في [VERIFY.md](VERIFY.md)، وتعمل من نسخة جديدة من هذا المستودع بأدوات موجودة في كل جهاز: `sha256sum` و`openssl`.
The full steps, with ready commands, are in [VERIFY.md](VERIFY.md). They work from a fresh clone of this repository with tools every machine has: `sha256sum` and `openssl`.

## ما في المستودع — What is in here

| الملف | ما هو |
|---|---|
| `ledger-public.json` | السجل للقراءة الآلية — the ledger, machine-readable |
| `ledger-public.md` | نفس السجل في جدول مقروء — the same record as readable tables |
| `timestamps/` | صور السجل وأختامها: RFC 3161 و OpenTimestamps — ledger snapshots and their tokens |
| `VERIFY.md` | خطوات التحقق — the verification steps |

## الحقوق — Rights

كل عمل هنا مملوك لصاحبه: **© جمال أيمن**. وجود البصمة في هذا المستودع لا يمنح أحداً حق استخدام العمل. يمكنك قراءة هذا السجل والتحقق منه ونشره كما هو.
Every work listed here belongs to its author: **© Gamal Ayman**. A fingerprint in this repository grants no right to use the work. You may read, verify and redistribute this record itself.

لا يحتوي هذا المستودع أي بيانات شخصية: لا رقم قومي، ولا عنوان، ولا هاتف، ولا بريد.
This repository contains no personal data: no national ID, no address, no phone number, no email.

---

**أين النسخ الأخرى — Where the other copies are:** [WHERE-TO-FIND.md](WHERE-TO-FIND.md)
