# استوديو سلامة الملفات وبصمات الهاش | File Integrity & Hash Studio

**المبرمج مرتضى / Programmer Mortada**

- 🌐 المعاينة / Preview: https://murtaza-omr.github.io/file-integrity-hash-studio/
- 📦 المستودع / Repository: https://github.com/Murtaza-omr/file-integrity-hash-studio

---

## العربية

### الوصف
أداة أمن سيبراني دفاعية تحسب بصمات SHA لأي ملف أو نص وتتحقق من سلامته، وتكشف الملفات المكررة، وتفحص بنية الملف الحقيقية — كل ذلك **محلياً بالكامل داخل متصفحك** عبر WebCrypto. ملفاتك ونصوصك المحسوبة لا تُرفع أبداً؛ فقط أسئلة صابونة العامة تُرسل إلى خدمة صابونة، ولا توجد بيانات وهمية: لوحة التحكم تبدأ فارغة بصدق وتُحسب مؤشراتها من ملفاتك الفعلية.

### الميزات
- **حساب البصمات:** سحب وإفلات أو اختيار عدة ملفات، أو هاش نص UTF-8 مع عدد البايتات. خوارزميات SHA-1 / SHA-256 / SHA-384 / SHA-512 (الافتراضي SHA-256) مع إعادة حساب الكل عند التغيير، ووقت حساب حقيقي لكل ملف، وزر نسخ، ومبدّل أحرف كبيرة/صغيرة.
- **التحقق:** الصق بصمة متوقعة وقارنها بملف أو نص — تُكتشف الخوارزمية تلقائياً من الطول (40/64/96/128)، وتُتجاهل حالة الأحرف والمسافات، مع حكم واضح: تطابق / عدم تطابق، ومعالجة صادقة للبصمات غير الصالحة.
- **المانيفست:** تصدير قائمة بصمات JSON أو نص بصيغة sha256sum، واستيراد مانيفست (JSON أو نص) والتحقق من الملفات الحالية ضده مع ملخص مطابق/مختلف/مفقود/إضافي.
- **كشف التكرارات:** تجميع الملفات المتطابقة البصمة والحجم وحساب الحجم المهدر فعلياً.
- **الفحص الجنائي:** النوع الحقيقي من البايتات السحرية (PNG/JPEG/GIF/PDF/ZIP/GZIP/ELF/PE/MP3/MP4/WEBP/SQLite/نص) مع تحذير عند اختلاف الامتداد، إنتروبيا شانون من البايتات الفعلية (مع ذكر حجم العينة للملفات الضخمة)، عارض Hex بترقيم صفحات، ومدرج تكراري للبايتات.
- **تجربة الانهيار:** نصّان وبصمتا SHA-256 حقيقيتان مع نسبة البتات المختلفة وشبكة بصرية.
- **ملفات عيّنة مولّدة حقيقياً** داخل المتصفح للتنزيل والتجربة، ومانيفست عيّنات جاهز للتحقق.
- **لوحة تحكم حية** في صدارة الواجهة: ملفات محسوبة، إجمالي البايتات، تكرارات ومهدر، نتائج التحقق، سرعة هاش مقاسة فعلياً (MB/s)، متوسط الإنتروبيا، ورسوم متحركة من بياناتك.
- **صابونة AI:** مساعد داخل المشروع يجيب عن أسئلة المشروع وبياناتك الحالية محلياً، والأسئلة العامة عبر خدمة صابونة — دون أي مفتاح منك.
- ثنائي اللغة بالكامل (عربي RTL / English LTR)، تصميم زجاجي داكن حديث، يعمل على الهاتف.

### طريقة الاستخدام
1. افتح رابط المعاينة أعلاه (يتطلب سياقاً آمناً HTTPS لعمل WebCrypto).
2. اسحب ملفاتك إلى منطقة الإفلات أو اضغط لاختيارها — أو جرّب زر «إضافة العيّنات للاستوديو» أولاً، ثم «تحميل مانيفست العيّنات» للتحقق منها (بهذا الترتيب).
3. اختر الخوارزمية من الأعلى؛ ستُعاد حسابات كل الملفات فوراً.
4. للتحقق: الصق البصمة المتوقعة في قسم التحقق، اختر الهدف، واضغط «تحقق الآن».
5. صدّر مانيفست JSON/TXT لمشاركة بصماتك، أو استورد مانيفستاً للتحقق من ملفاتك ضده.
6. اضغط أي ملف لفحصه جنائياً: نوعه الحقيقي وإنتروبياه وبايتاته بصيغة Hex.
7. جرّب قسم الانهيار: غيّر حرفاً واحداً وشاهد تغيّر البصمة بالكامل.

### ملاحظة صادقة
ملفاتك ونصوصك المحسوبة لا تُرفع أبداً؛ فقط أسئلة صابونة العامة تُرسل إلى خدمة صابونة. الملفات الأكبر من 512MB تُتخطى مع تنبيه صريح. البصمة تُحسب دائماً على الملف كاملاً، أما للملفات الأكبر من 32MB فيُحتفظ بأول 1MB فقط للفحص الجنائي وتُحسب الإنتروبيا والمدرج من هذه العيّنة مع ذكر حجمها بصدق.

### التواصل
- إنستغرام: [@hd34](https://instagram.com/hd34)
- هاتف: [+17633422732](tel:+17633422732)
- هاتف: [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**

---

## English

### Description
A defensive cybersecurity tool that computes SHA fingerprints for any file or text, verifies integrity, finds duplicate files, and inspects a file's real structure — all **entirely locally in your browser** via WebCrypto. Your files and hashed text are never uploaded; only general Sabouna questions are sent to the Sabouna service, and there is no fake data: the dashboard starts honestly empty and its indicators are computed from your actual files.

### Features
- **Hashing:** drag & drop or pick multiple files, or hash UTF-8 text with byte count. SHA-1 / SHA-256 / SHA-384 / SHA-512 (default SHA-256), recomputing everything when the algorithm changes, real per-file timing, copy button, upper/lowercase hex toggle.
- **Verification:** paste an expected hash and compare it against a file or text — the algorithm is auto-detected from length (40/64/96/128), case and whitespace are ignored, with a clear MATCH / MISMATCH verdict and honest handling of invalid hashes.
- **Manifest:** export a hash list as JSON or sha256sum-style text; import a manifest (JSON or text) and verify current files against it with a matched/mismatched/missing/extra summary.
- **Duplicate detection:** groups files with identical hash and size and computes wasted bytes for real.
- **Forensics:** real type from magic bytes (PNG/JPEG/GIF/PDF/ZIP/GZIP/ELF/PE/MP3/MP4/WEBP/SQLite/text) with an extension-mismatch warning, Shannon entropy from actual bytes (sample size stated for huge files), a paged hex viewer, and a byte histogram.
- **Avalanche demo:** two texts, two real SHA-256 digests, differing-bits percentage and a bit-diff grid.
- **Real generated sample files** created in-browser for download and testing, plus a ready sample manifest.
- **Live dashboard** at the top: files hashed, total bytes, duplicates and waste, verification results, measured hash throughput (MB/s), average entropy, and animated charts from your data.
- **Sabouna AI:** an in-project assistant answering project and live-data questions locally, and general questions via the Sabouna service — no key needed from you.
- Fully bilingual (Arabic RTL / English LTR), modern dark glass design, mobile friendly.

### How to use
1. Open the preview link above (a secure HTTPS context is required for WebCrypto).
2. Drag your files onto the drop zone or click to pick them — or try "Add samples to studio" first, then "Load sample manifest" to verify them (in that order).
3. Pick the algorithm at the top; all files are recomputed instantly.
4. To verify: paste the expected hash in the Verify section, choose the target, press "Verify now".
5. Export a JSON/TXT manifest to share your hashes, or import one to check your files against it.
6. Click any file to inspect it: real type, entropy, and hex bytes.
7. Try the avalanche section: change one character and watch the whole hash change.

### Honest note
Your files and hashed text are never uploaded; only general Sabouna questions are sent to the Sabouna service. Files larger than 512MB are skipped with an explicit notice. The hash is always computed over the full file, while for files larger than 32MB only the first 1MB is kept for forensics and entropy/histogram are computed from that sample, with the sample size stated honestly.

### Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732)
- Phone: [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
