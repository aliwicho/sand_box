# AI Project Handoff

## 1. ملخص المشروع والهدف (Overview & Goal)
- **المشروع:** AR Sandbox — صندوق رمل حقيقي يعرض تضاريس طبوغرافية حية باستخدام Kinect V1 وبرمجيات معالجة العمق وبروجيكتور.
- **الغرض:** مشروع أكاديمي لمشاركة طلابية / حدث جامعي.
- **الهدف المباشر:** تنظيم نسخة العمل وربط مجلد Windows بمستودع GitHub، ثم اختبار Magic-Sand على Windows 11. إذا ثبت وجود عائق تقني جوهري، ننتقل إلى SARndbox الأصلي على Linux.
- **المهلة:** سبعة أيام كحد أقصى للنسخة الأساسية.

## 2. الحالة الحالية (Current Status)

### المُنجَز (Done)
- تم تحديد كاميرا المشروع: **Kinect V1 for Xbox 360**.
- المستخدم أكد توفر وصلة الكهرباء وUSB.
- Windows 11 يتعرف على أجهزة Kinect التالية في Device Manager:
  - Kinect for Windows
  - Kinect for Windows Audio Array Control
  - Kinect for Windows Camera
  - Kinect for Windows Device
  - Kinect for Windows Security Control
- تم تشغيل Kinect Explorer WPF.
- المستخدم أكد أن صورة العمق تتغير مع حركة اليد.
- تم فتح Kinect Studio v1.8، وظهر Kinect Explorer WPF بعد Refresh، ثم أكد المستخدم نجاح Connect.
- تم فحص مستودع GitHub: `aliwicho/sand_box`، الفرع الافتراضي `main`، وكان فارغاً عند الفحص الأولي.
- تمت إضافة ملفات التوثيق الأولية إلى مستودع GitHub: `README.md`, `HANDOFF.md`, `FILE_INDEX.md`, `.gitignore`.

### قيد العمل (In Progress)
- فحص المجلد المحلي `C:\Users\GE75\Documents\sand box` مباشرةً: لم يتم ذلك بعد.
- لم يتم تأكيد Magic-Sand upstream repository/release أو تنزيله أو بناؤه.
- لم يتم اختبار Kinect داخل Magic-Sand.
- لم يتم توصيل أو معايرة البروجيكتور بعد (لا توجد نتيجة اختبار موثقة).

### المشاكل والأخطاء (Blockers & Failed Attempts)
- لا توجد محاولة فاشلة موثقة حتى الآن.
- Windows 11 25H2 أحدث من بيئة الدعم الأصلية لبعض أدوات Kinect القديمة؛ التوافق مع Magic-Sand وSDK يحتاج اختباراً.
- لا تعتبر نافذة Kinect Studio وحدها دليلاً على أن تطبيق AR Sandbox يعمل؛ هي أداة مساعدة للتسجيل/تشغيل بيانات Kinect.
- لم يتم إثبات توافق Magic-Sand مع نسخة Kinect/SDK الموجودة على الجهاز.

## 3. القرارات والقواعد التقنية (Decisions & Constraints)
- نظام التشغيل الأساسي: Windows 11 25H2 (Build 26200.10251).
- محرر التطوير: Visual Studio Code.
- مجلد العمل المطلوب: `C:\Users\GE75\Documents\sand box`.
- مستودع GitHub: https://github.com/aliwicho/sand_box.git
- العتاد: Kinect V1 Xbox 360، ومحول الطاقة/USB متوفران.
- المسار الأول: Magic-Sand على Windows.
- المسار الاحتياطي: SARndbox الأصلي على Linux إذا تعذر مسار Windows.
- لا تثبّت أو تحمّل أدوات خارج مجلد المشروع إلا إذا فرض المثبّت ذلك؛ وثّق الاستثناء.
- لا تستخدم Zadig أو تستبدل تعريفات USB قبل التحقق من متطلبات التطبيق وحفظ حالة التعريفات الحالية.
- لا تنشئ ملفات أو مجلدات مكررة. اقرأ README ثم HANDOFF ثم FILE_INDEX قبل كل مهمة.
- الأولوية للـ MVP: depth input، terrain، elevation colors، contour lines، camera/projector calibration، projection.
- الميزات الإضافية مؤجلة إلى ما بعد نجاح الأساسيات.

## 4. الملفات والمراجع (Key Files & Context)
- `README.md`: هدف المشروع، البنية التقنية، خطة الأيام السبعة، قواعد AI، Git workflow ومراجع البداية.
- `HANDOFF.md`: هذه الوثيقة؛ حالة المشروع والقرارات والاختبارات والخطوة التالية.
- `FILE_INDEX.md`: فهرس الملفات لتقليل استكشاف غير ضروري.
- `.gitignore`: استثناء ملفات البناء والبيئة المحلية والأسرار.
- `docs/references.md`: روابط المصادر التي تم التحقق منها.
- `docs/test-log.md`: سجل اختبارات الأجهزة والبرامج.
- `docs/installation.md`: خطوات التثبيت بعد التحقق من الإصدارات.
- المسار المحلي المطلوب: `C:\Users\GE75\Documents\sand box` — لم يتم فحصه أو تعديله عن بُعد بعد.

## 5. خطوات البدء للذكاء الاصطناعي (Next Steps)
1. اقرأ `README.md` بالكامل.
2. اقرأ `HANDOFF.md` بالكامل.
3. اقرأ `FILE_INDEX.md` لتحديد الملفات المهمة.
4. افتح مجلد Windows المحلي وتحقق هل هو Git repository بالفعل؛ افحص `git status`, `git remote -v`, والفرع الحالي قبل أي تغيير.
5. إذا لم يكن مربوطاً بالمستودع، اربطه بالمستودع الموجود دون حذف أو استبدال الملفات المحلية. لا تنفذ clone فوق مجلد موجود.
6. بعد تأكيد المزامنة، تحقق من ملفات GitHub والتغييرات المحلية.
7. ابحث عن المصدر الأصلي الموثوق لـ Magic-Sand، ثم تحقق من إصدار Windows ومتطلبات openFrameworks/Visual Studio/Kinect قبل التنزيل.
8. حدّث هذا الملف بعد كل مرحلة بنتائج مؤكدة، بما فيها الأخطاء والمحاولات الفاشلة.
