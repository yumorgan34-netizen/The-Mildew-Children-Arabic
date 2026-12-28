<div dir="rtl" align="center">

# تعريب The Mildew Children — أطفال العفن

تعريب عربي كامل لِـ **The Mildew Children** (Steam AppID 2420350): الحوارات والقوائم والإعدادات والأوصاف والفصول والقصائد والشعار، مع خط عربي مدمج داخل ملفات اللعبة وإصلاح اتجاه الكتابة المتدرجة لتظهر الكلمات بالترتيب الطبيعي من أول كلمة على اليمين.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/The-Mildew-Children-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.0**](https://github.com/yumorgan34-netizen/The-Mildew-Children-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/The-Mildew-Children-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/The-Mildew-Children-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**The Mildew Children** لعبة مغامرات وقصص مرعبة من تطوير The Growing Stones. ينقل هذا التعريب **10,386 نصًا** إلى العربية الفصحى: الحوارات والأوصاف والقوائم والإعدادات والفصول، مع ترجمة صور الشعار والقصائد (الأبيقاراف) والخلفيات المعالَجة، وخط عربي كامل الأشكال مركّب داخل ملفات اللعبة نفسها.

- **عربية مباشرة بعد التثبيت:** العربية موضوعة في خانة اللغة الروسية داخل اللعبة، واللانشر يضبط `Settings.json` تلقائيًا (`Language = 0`) فتظهر الواجهة والنصوص عربية من أول تشغيل، ويُستعاد الإعداد الأصلي عند الإزالة.
- **الكتابة المتدرجة (typewriter) بالاتجاه الصحيح:** النصوص مخزّنة بترتيبها المنطقي مع تفعيل RTL، فيبدأ الكشف من **أول كلمة أعلى اليمين** ثم يتقدم يسارًا والأسطر من الأعلى للأسفل — لا تبدأ الجملة من آخر كلمة.
- **بلا BepInEx وبلا إنترنت وبلا Python:** اللانشر مستقل، والـ `Unity.TextMeshPro.dll` يبقى نسخته الأصلية دون ترقيع.

| | |
|---|---|
| **اللعبة** | The Mildew Children |
| **المعرّف على Steam** | [2420350](https://store.steampowered.com/app/2420350) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity 2021.3.45f1 (Mono) · TextMeshPro 3.0.6 |
| **الإصدار** | v1.0.0 — 2026-12-28 |
| **نصوص معرّبة** | 10,386 نصًا |
| **حجم حزمة ZIP** | 55.6 م.ب (58,309,432 بايت) |
| **صيغة التوزيع** | لانشر مستقل `TheMildewChildrenArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- 37 ملفًا داخل `TheMildewChildren_Data`:
  - `sharedassets0.assets` — كل النصوص العربية + الخط العربي + الصور المعالَجة.
  - `sharedassets0_test.assets` — القصيدة العربية (مشهد الفصل 11).
  - `Managed/Assembly-CSharp.dll` — RTL للخيارات ومحاذاة يمنى (بلا تعديل على TMP).
  - `level0..level33` — 34 مستوى بفواصل أسطر عربية دقيقة.
- **لانشر عربي مستقل:** يكتشف اللعبة تلقائيًا من Steam، يتحقق من بصمات نسختك الأصلية قبل أي تعديل، يأخذ نسخة احتياطية داخل مجلد اللعبة (`.tml_backup\1.0.0`)، يثبّت، ويضبط اللغة، ويزيل التعريب بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب.

## لقطات من الإصدار

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-launcher.png"><img src="docs/screenshots/01-launcher.png" width="420"></a><br><sub>واجهة اللانشر — الإصدار 1.0.0</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-poem.png"><img src="docs/screenshots/02-poem.png" width="420"></a><br><sub>القصيدة الافتتاحية بالعربية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-dialogue.png"><img src="docs/screenshots/03-dialogue.png" width="420"></a><br><sub>الحوار داخل اللعبة بالعربية واتجاه صحيح</sub></td>
<td align="center" width="50%"><sub>النص يبدأ من أول كلمة أعلى اليمين ويتقدم في ترتيب القراءة الطبيعي.</sub></td>
</tr>
</table>

## قبل التثبيت

- نسخة أصلية من **The Mildew Children** على Steam (رقم اللعبة 2420350) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة (إن جرّبت تعريبًا قديمًا أزله أولًا).

## التثبيت

1. نزّل الحزمة `The_Mildew_Children_ar_v1.0.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `TheMildewChildrenArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة من Steam أو من زر **«تشغيل اللعبة»**.

### بديل بسطر الأوامر

```bat
TheMildewChildrenArabic.exe --install   --game "مسار مجلد اللعبة"
TheMildewChildrenArabic.exe --check     --game "مسار مجلد اللعبة"
TheMildewChildrenArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد الملفات الأصلية الـ37 وملف `Settings.json` إلى حالته السابقة، ويحذف ما أُضيف.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile The_Mildew_Children_ar_v1.0.0.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `795ac0a9d04efcf26087ea22ea35a583a9812d883f2c7e883d28b8307ff0ca77`

## ملاحظات

- التعريب يظهر عبر اختيار اللغة الروسية في اللعبة (حيث وُضعت العربية). إن غيّرت اللغة من داخل اللعبة فستظهر لغة أخرى؛ أعد اختيار الروسية أو أعد تشغيل التثبيت.
- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها الأصلية؛ يرفض اللانشر النسخة غير المطابقة بدل إتلافها، حدّث الحزمة عند الحاجة.
- الصوت والأفلام تبقى بلغاتها الأصلية، والتعريب يغطي النصوص والصور المعالَجة المذكورة أعلاه.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.

## الحقوق

- **اللعبة:** The Mildew Children — جميع الحقوق لأصحابها ومطوّريها (The Growing Stones).
- **الترجمة والتعريب:** من إنتاج The Missing Level — ألعبني بالعربي (ترجمة المؤلف الخاصة).
- **الخط:** خط عربي مدمج في ملفات اللعبة (Tajawal — SIL Open Font License 1.1) مع خط اللعبة الأصلي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

A complete Arabic localization for **The Mildew Children** (Steam AppID 2420350): 10,386 dialogue lines, descriptions, menus, settings, chapter texts, poems and logo images, with an embedded Arabic font and a typewriter reveal order fixed to start from the first word on the right. 37 files are installed into `TheMildewChildren_Data` (`sharedassets0.assets`, `sharedassets0_test.assets`, `Assembly-CSharp.dll`, `level0..33`); the original `Unity.TextMeshPro.dll` is kept untouched. The standalone Arabic launcher detects the Steam install, verifies original file hashes, backs up automatically in `.tml_backup\1.0.0`, sets `Settings.json` `Language` to the Russian slot that carries Arabic, and restores everything on uninstall. No BepInEx, no Python, no network. Unofficial fan localization by The Missing Level; the game and its assets belong to The Growing Stones.
