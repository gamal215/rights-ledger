# التحقق — Verification

هذه الخطوات تعمل من نسخة جديدة من هذا المستودع، بأدوات موجودة في لينكس وماك وأي Git Bash على ويندوز. لا تحتاج أي أداة من عندنا، ولا أن تثق بأي طرف.
These steps work from a fresh clone of this repository, with tools present on Linux, macOS and any Git Bash on Windows. They need no tool of ours, and no trust in anyone.

```
git clone https://github.com/gamal215/rights-ledger.git
cd rights-ledger
```

## ١. اختر صورة سجل — Pick a snapshot

كل ملف في `timestamps/` اسمه `ledger-<UTC>.json`. أحدثها آخرها ترتيباً. بصمته مكتوبة في `timestamps/SNAPSHOTS.md`.
Each file in `timestamps/` is named `ledger-<UTC>.json`. The newest is the last in sort order. Its hash is listed in `timestamps/SNAPSHOTS.md`.

## ٢. احسب البصمة وقارنها — Compute the hash and compare

```
sha256sum timestamps/ledger-20261207T172932Z.json
```

يجب أن تطابق البصمة المكتوبة في `timestamps/SNAPSHOTS.md` لنفس الملف. هذا يثبت أن الملف وصل إليك كما خُتم، لم يُعدَّل في الطريق.
The output must equal the hash listed for that file in `timestamps/SNAPSHOTS.md`. That proves the file reached you as it was stamped, unaltered on the way.

## ٣. تحقق من الختم — Verify the time stamp

**ختم DigiCert** (الملفات المنتهية بـ `.digicert.tsr`):
```
openssl ts -verify -in timestamps/ledger-20261207T172932Z.digicert.tsr \
  -data timestamps/ledger-20261207T172932Z.json \
  -CAfile /etc/ssl/certs/ca-certificates.crt
```

**ختم FreeTSA** (الملفات المنتهية بـ `.tsr`، ومعها شهاداتها في نفس المجلد):
```
openssl ts -verify -in timestamps/ledger-20261206T145459Z.tsr \
  -data timestamps/ledger-20261206T145459Z.json \
  -CAfile timestamps/freetsa-cacert.pem -untrusted timestamps/freetsa-tsa.crt
```

النتيجة المطلوبة: `Verification: OK`. على ماك استخدم `-CAfile /etc/ssl/cert.pem` لختم DigiCert.
Expected: `Verification: OK`. On macOS use `-CAfile /etc/ssl/cert.pem` for DigiCert.

لرؤية الوقت والجهة:
```
openssl ts -reply -in timestamps/ledger-20261207T172932Z.digicert.tsr -text | grep -E 'Time stamp|Serial|TSA'
```

## ٤. تحقق من بيتكوين — Verify the Bitcoin anchor

```
pip install opentimestamps-client
ots verify timestamps/ledger-20261207T172932Z.json.ots
```

أو ارفع الملفين على <https://opentimestamps.org> واضغط Verify. أختام ٦ ديسمبر ٢٠٢٦ مربوطة بالكتلتين 979031 و979032، ويمكن رؤيتهما على <https://blockstream.info/block-height/979031>.
Or upload the two files at <https://opentimestamps.org> and press Verify. The 6 Dec 2026 tokens are anchored in blocks 979031 and 979032, visible at <https://blockstream.info/block-height/979031>.

## ٥. اربط العمل بالسجل — Match a work to the ledger

خذ الملف الذي بين يديك واحسب بصمته:
```
sha256sum your-file.pdf
```

ابحث عن البصمة في `ledger-public.md` أو `ledger-public.json`. إن وجدتها مطابقة، فالملف الذي بين يديك هو نفسه الذي كان موجوداً في التاريخ المكتوب بجانب البصمة، ووقّعت عليه جهة توقيت مستقلة في ذلك الوقت.
Hash the file you hold, then look for that hash in `ledger-public.md` or `ledger-public.json`. If it matches, your file is the one that existed at the date recorded beside that hash, and an independent authority signed for that moment.

## ما لا تفعله هذه الخطوات — What these steps do not do

لا تثبت أن العمل جيد أو أصلي أو أن الفكرة محمية، ولا تحدد من كتبه. تثبت أن الملف بعينه كان موجوداً في ذلك الوقت، لا أكثر ولا أقل.
They do not prove the work is good, original, or that an idea is protected, and they do not establish who wrote it. They prove that this exact file existed at that moment, nothing more and nothing less.

## الاختبار — Tested

نُفِّذت الخطوات ٢ و٣ على `ledger-20261207T172932Z.json` من نسخة جديدة في ٧ ديسمبر ٢٠٢٦: البصمة طابقت، و`openssl` أعاد `Verification: OK`.
Steps 2 and 3 were run on `ledger-20261207T172932Z.json` from a fresh copy on 7 Dec 2026: the hash matched and `openssl` returned `Verification: OK`.
