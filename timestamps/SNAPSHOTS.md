# صور السجل وأختامها — Snapshots and their tokens

| صورة السجل | SHA-256 | الختم | الجهة والنتيجة والوقت |
|---|---|---|---|
| `ledger-20261206T143621Z.json` | `55041e5c0e090a43472c903ff82f4099ceeb10198e7d510447100322db41223e` | `ledger-20261206T143621Z.tsr` | FreeTSA — OK — Time stamp: Dec  6 14:36:21 2026 GMT |
| `ledger-20261206T143946Z.json` | `b90030138c8ff5950d7f3e43026299218880fa59ad5f0fb57b156515c5709184` | `ledger-20261206T143946Z.tsr` | FreeTSA — OK — Time stamp: Dec  6 14:39:46 2026 GMT |
| `ledger-20261206T144542Z.json` | `98b95e37244973118250f6e6f5a853280e3fff31d778f85f52452596c011e085` | `ledger-20261206T144542Z.tsr` | FreeTSA — OK — Time stamp: Dec  6 14:45:42 2026 GMT |
| `ledger-20261206T145459Z.json` | `08714e617a479f88ddfd6946469a2bfd5f32e144f07a92b7336bfd380611b430` | `ledger-20261206T145459Z.tsr` | FreeTSA — OK — Time stamp: Dec  6 14:54:59 2026 GMT |
| `ledger-20261207T171935Z.json` | `6ccacb4e5e0d195e1c1972f750dc0a12f596ceac974a1108af9ea5a8ef0feeb1` | `ledger-20261207T171935Z.digicert.tsr` | DigiCert — OK — Time stamp: Dec  7 17:20:42 2026 GMT |
| `ledger-20261207T172618Z.json` | `6c81bb7bec5dad1e97875564b73a48e5d970727d24f2d288fd7f77b3c8ccbb10` | `ledger-20261207T172618Z.digicert.tsr` | DigiCert — OK — Time stamp: Dec  7 17:26:19 2026 GMT |
| `ledger-20261207T172848Z.json` | `e3302873a4cbfe3fda376583bd9c41348a1552df5158c7b0524a032a09464bba` | `ledger-20261207T172848Z.digicert.tsr` | DigiCert — OK — Time stamp: Dec  7 17:28:48 2026 GMT |
| `ledger-20261207T172913Z.json` | `8cec05776400248cf64b9c0e294e9cef4aeced0dde17904c98d2ad66c540001c` | `ledger-20261207T172913Z.digicert.tsr` | DigiCert — OK — Time stamp: Dec  7 17:29:13 2026 GMT |
| `ledger-20261207T172932Z.json` | `a30e58f2a3d46bd58ddb834678edf365454b682b2a41b42aeb0b8f040cabfcb2` | `ledger-20261207T172932Z.digicert.tsr` | DigiCert — OK — Time stamp: Dec  7 17:29:32 2026 GMT |
| `ledger-20261210T070016Z.json` | `66f83541adb5b7d6c4308a64274f3fed01cb5ab1028e93dd4e0bad0924c44804` | `ledger-20261210T070016Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 07:00:21 2026 GMT |
| `ledger-20261210T102937Z.json` | `b5540ad0023e756678a09039374057865c2cde649bdab0f127408576b1eaf573` | `ledger-20261210T102937Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:29:37 2026 GMT |
| `ledger-20261210T103404Z.json` | `c91025179620b02cc5c606c1e238281b937c9ad5523001d254d48ca1dcabc7ce` | `ledger-20261210T103404Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:34:04 2026 GMT |
| `ledger-20261210T103710Z.json` | `c92d7c7f5499a7266748441634570e0aa02ff898cdf652928ef0ea9ab8f66d0b` | `ledger-20261210T103710Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:37:10 2026 GMT |
| `ledger-20261210T104034Z.json` | `b2b26704cbdf2e32008ef970fcb32ebac89ca8dba22fa3c20669ab41ac2f8572` | `ledger-20261210T104034Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:40:34 2026 GMT |
| `ledger-20261210T104316Z.json` | `e5e2612612c51801a3a5ace43c935f608df8c1a2431bad987634b74c5630d873` | `ledger-20261210T104316Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:43:16 2026 GMT |
| `ledger-20261210T104646Z.json` | `7519ceef2f4dcb42e6850637f4dbbeac9c25b06cb2e8761424a3bfedb6ff8f10` | `ledger-20261210T104646Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:46:46 2026 GMT |
| `ledger-20261210T104921Z.json` | `684240afc28f1b109717809dbe260ede1e5e4b088de398733493383f64ae6387` | `ledger-20261210T104921Z.digicert.tsr.b64` | DigiCert — OK — Time stamp: Dec 10 10:49:21 2026 GMT |
ملف `.b64` هو الختم نفسه بترميز base64، لأن رفع الملفات الثنائية لم ينجح من جلسة المتصفح. فكّه قبل التحقق:
The `.b64` file is the same token in base64, because the browser session could not upload binary files. Decode it before verifying:

```
base64 -d timestamps/ledger-20261210T104921Z.digicert.tsr.b64 > ledger-20261210T104921Z.digicert.tsr
openssl ts -verify -in ledger-20261210T104921Z.digicert.tsr -data timestamps/ledger-20261210T104921Z.json -CAfile /etc/ssl/certs/ca-certificates.crt
```
