<div align="center">

![القرآن الكريم • The Noble Quran](assets/share-3.jpg)

# القرآن الكريم · The Noble Quran

[**فتح التطبيق ↗**](https://mostafaelqaseir.github.io/quran/)　 ·　 [English](#english)　 ·　 [الهيكل · Structure](#structure)

</div>

<div dir="rtl">

## نظرة عامة

مصحف للقراءة والاستماع ودراسة الآيات. افتح صفحة من مصحف المدينة، ثم اختر آية للاطلاع على تفسيرها وإعرابها.

**مصحف المدينة وشجرة التجويد والتفاسير والمحفوظات والمتون**

افتح **المكتبة الشاملة** وجرّب البحث عن «السعدي». يمكنك اختيار قسم ثم الضغط على عنوان لقراءة الكتاب في موقعه الأصلي. يضم الفهرس ٧٣٨ مدخلًا للعناوين والمؤلفين، ويُحمّل عند فتحه فقط. البحث في نصوص الكتب متاح عبر رابط الشاملة.

يشارك زر **مشاركة التطبيق** وصفًا ورابطًا، وينسخهما عند غياب المشاركة الأصلية. معاينة الصورة تعتمد على التطبيق المستقبِل.

</div>

<p align="center"><img src="assets/screens.jpg" width="760" alt="الشاشة الرئيسية ونتائج البحث • Home and catalogue search"></p>

## English

Read the Madinah Mushaf, listen to recitations and explore a verse through tafsir and Arabic grammar.

**Mushaf, tajweed tree, commentary, bookmarks and study texts**

Open **المكتبة الشاملة** and try `السعدي`. Filter by category or author. The 738-entry title index loads on demand. Full texts open on Shamela. **مشاركة التطبيق** shares the app description and URL or copies them. Link previews depend on the receiving client.

## Structure

| Path | الوظيفة | Responsibility |
| --- | --- | --- |
| `index.html` | مصحف المدينة وشجرة التجويد والتفاسير والمحفوظات والمتون | Mushaf, tajweed tree, commentary, bookmarks and study texts |
| `assets/library.js` | فلترة الفهرس ومشاركة التطبيق | Catalogue filters and share controls |
| `assets/fonts/amiri-quran.woff2` | خط المصحف (SIL OFL) | Quran font |
| `assets/voice.js` | القراءة الصوتية والبحث بالصوت | Read-aloud and voice search |
| `assets/shamela.json` | القسم ومعرّف الكتاب والعنوان والمؤلف | Category ID, book ID, title, author |
| `assets/share-3.jpg` | غلاف معاينة الرابط | Social preview, 1200 × 630 |
| `assets/screens.jpg` | لقطات من واجهة الهاتف | Mobile screenshots |
| [APPLE-UI-INSTRUCTIONS.md](APPLE-UI-INSTRUCTIONS.md) | دليل التصميم | Interface guidelines |

### التشغيل والتحديث · Run and maintain

```sh
python3 -m http.server 8000
```

من جذر المشروع افتح [النسخة المحلية](http://localhost:8000/). حدّث الفهرس من أقسام الشاملة مع الحفاظ على ترتيب الحقول ومعرّفات الكتب. اختبر البحث والمشاركة على هاتف قبل النشر.

Serve the repository root and open [localhost](http://localhost:8000/). No build or API key is required. Refresh the catalogue from the relevant categories, preserve IDs and field order, then test search and sharing. GitHub Pages serves the root of `main`.

### المصادر · Sources

[التفسير](https://shamela.ws/category/3) · [علوم القرآن](https://shamela.ws/category/4) · [القراءات](https://shamela.ws/category/5)

الفهرس لقطة ثابتة من العناوين، ولا يشمل ترخيصًا لإعادة نشر الكتب أو التسجيلات.  
This catalogue is a static snapshot. Linked editions and recordings retain their respective rights.

[Quran](https://mostafaelqaseir.github.io/quran/) · [Hadith](https://mostafaelqaseir.github.io/wahat-al-hadith/) · [Oasis](https://mostafaelqaseir.github.io/wahat-al-ulum/)

<details><summary>المزايا والمنهجية · Detailed features and methodology</summary>

- **مصحف المدينة التفاعلي**: 604 صفحات بثيمات زجاجية، والضغط على الآية أو الكلمة يفتح تفسيرها وإعرابها وسبب نزولها.
- **شجرتا المصحف والتجويد**: تنقّل بصري من السورة إلى الآية، ومن حكم التجويد إلى أمثلته الملوّنة في المصحف.
- **التفسير والإعراب وأسباب النزول**: من كتب كلاسيكية موثقة، مع بحث ومقارنة بين كتب الإعراب.
- **الاستماع**: مشغّل عائم وبحث عن المشايخ والروايات من mp3quran.
- **«القرآن تدبّر وعمل»**: قارئ PDF محلي بوقفات لكل آية يحفظ موضعك ويستعيده.
- **«محفوظاتي»**: إشارات مرجعية وحفظ صفحة المدينة وموضع آخر قراءة.
- **أقسام معرفية**: غريب القرآن، آراء العلماء المعاصرين، وأحكام العربية.
- **تصميم Apple**: Liquid Glass فاتح افتراضيًا، مظهر فاتح/داكن/النظام، عربي RTL كامل، يعمل على الجوال والكمبيوتر.
- **Interactive Madinah Mushaf**: all 604 pages with glass themes; tap an ayah or word for its tafsir, i'rab (grammar parsing), and occasion of revelation.
- **Two trees**: visual navigation from surah to ayah, and from each tajweed rule to its colored examples in the text.
- **Tafsir, i'rab & asbab al-nuzul** from documented classical books, with search and side-by-side i'rab book comparison.
- **Listening**: floating player with reciter and riwayah search via mp3quran.
- **"Quran: Tadabbur & Action"**: a local PDF reader with a reflection stop for every ayah that remembers your place.
- **Bookmarks**: saved ayahs, saved Mushaf page, and last-read position.
- **Knowledge sections**: rare Quranic words, contemporary scholars' views, and Arabic grammar rules.
- **Apple design**: light-first Liquid Glass, light/dark/system appearance, full Arabic RTL, phone and desktop.

</details>


## بطاقة المشاركة والصوت الطبيعي

زر «مشاركة كبطاقة» يرسم النص صورة (`assets/card.js`). القراءة الآلية تستعمل صوت «كريم» المفتوح من `/wahat-al-ulum/assets/tts/`، وتفاصيله وتراخيصه في README ذلك المجلد. إن لم يتوفر يُستعمل صوت الجهاز. تُنسخ `card.js` و`voice.js` كما هما من `wahat-al-ulum/assets/js/`.
