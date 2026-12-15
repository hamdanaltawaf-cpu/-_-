# تسليم سياق إدارة الجهاز — متابعة في محادثة ChatGPT جديدة

**تاريخ إعداد الملف:** 2026-11-20  
**المستودع:** `hamdanaltawaf-cpu/-_-`  
**الفرع:** `main`  
**المرجع الأساسي:** `docs/system/SYSTEM-PROFILE.md`

> هذا الملف نقطة تسليم للمحادثة الجديدة. الملف المرجعي أعلاه يحتوي السجل التفصيلي والمواصفات والفحوصات؛ اقرأه قبل طلب معلومات سبق جمعها.

## دور المساعد وقواعد العمل
- يعمل المساعد كـ System Architect & AI SysAdmin للجهاز الشخصي: التخطيط، التشخيص، تحليل النتائج، وتوثيق GitHub. المستخدم هو من ينفذ الأوامر على Windows.
- أسلوب المستخدم: العربية باللهجة اليمنية، هادئ، مختصر، وخطوات قليلة قابلة للنسخ.
- التشخيص أولاً وبالتدرج؛ لا نكرر الفحوصات دون سبب.
- أوامر القراءة فقط أولاً. لا تثبيت أو إزالة برامج، أو حذف بيانات، أو تعديل إعدادات/services/registry، إلا بعد موافقة واضحة من المستخدم.
- لا تدّعِ أن إجراء محلي تم؛ نحتاج تأكيد المستخدم أو مخرجات تحقق.
- تحديث `docs/system/SYSTEM-PROFILE.md` بعد كل جلسة تشخيص/قرار مهم، مع حالة مؤكدة مقابل غير مؤكدة.
- لا تعتبر مرحلة من خطة الجهاز مكتملة بلا أدلة موثقة.

## الجهاز
- Lenovo ThinkPad T470، model 20HD000MMX.
- Intel Core i5-7300U 2.60GHz، 2 cores / 4 logical processors.
- RAM: 8GB (7.84GB usable)، شريحة واحدة، 2133MHz.
- Windows 10 Pro 22H2، build 19045، 64-bit، UEFI.
- BIOS Lenovo N1QETA4W 1.79.
- Secure Boot On، VBS On، Kernel DMA Protection Off، Hypervisor detected.
- Intel HD Graphics 620، driver 26.20.100.6709، 1920x1080.
- Samsung NVMe SSD MZVLB256HAHQ-000L7، نحو 238.5 GiB.
- آخر مساحة C موثقة: Free 15,475,662,848 bytes (نحو 14.41 GiB / 15.48 GB عشري) في 2026-11-09؛ يلزم تحديثها بعد عمليات إزالة المتصفحات.
- Battery 01AV421: design 24,000mWh، full charge 21,030mWh، 379 cycles، صحة تقديرية 87.6%.

## الحالة الحالية للمتصفحات
### مؤكد
- Chrome 156.0.8078.82؛ بيانات `%LOCALAPPDATA%\\Google\\Chrome` نحو 2.76 GB.
- Edge 152.0.4191.66؛ بيانات `%LOCALAPPDATA%\\Microsoft\\Edge` نحو 0.75 GB.
- Edge WebView2 Runtime 152.0.4191.66: مكوّن runtime، لا تحذفه كمتصفح.
- Firefox 159.0.1 (x64 ar)؛ بيانات `%APPDATA%\\Mozilla\\Firefox` نحو 0.18 GB.
- Vivaldi جُرّب، ولم يظهر خيار واجهة عربية؛ قرر المستخدم إزالته. لم يتأكد توثيقياً فحص ما بعد الإزالة.
- Brave ثُبّت؛ العربية أضيفت عبر `brave://settings/languages` واختيار Display Brave in this language ثم Relaunch. المستخدم أكد أن واجهة Brave أصبحت عربية.
- Brave المرشح للاعتماد؛ لا تزال بياناته/حجمه واختبار المواقع والإضافات غير مجرودة.
- المستخدم قرر: **حذف Firefox والاعتماد على Brave**. لم يؤكد حذف Firefox بعد.
- لا يوجد دليل على إزالة Chrome أو Edge؛ لا تحذف أيّاً منهما حالياً.

### الخطوة التالية المباشرة: إرشاد المستخدم لحذف Firefox
1. أغلق Firefox.
2. Windows Settings > Apps > Apps & features.
3. ابحث عن Mozilla Firefox (x64 ar) > Uninstall.
4. أكمل معالج Firefox: Next > Uninstall > Finish.
5. لا تختَر حذف بيانات Firefox/Profile إذا كان الخيار موجوداً؛ الهدف إزالة البرنامج فقط والمحافظة على البيانات حتى التحقق. لا تحذف `%APPDATA%\\Mozilla\\Firefox` يدويًا.
6. بعد التنفيذ، اطلب تأكيد المستخدم، ثم فحص قراءة فقط: هل Firefox ما زال في قائمة البرامج؟ هل توجد عملية firefox؟ وقياس المساحة الحرة C.
7. وثّق نتيجة الإزالة الفعلية، المساحة التي تغيرت (لا تنسب كل الفرق للبرنامج دون مقارنة)، وما إذا بقي profile. حدّث SYSTEM-PROFILE.

مرجع Mozilla الرسمي للإزالة: https://support.mozilla.org/en-US/kb/uninstall-firefox-from-your-computer

## خطة المتصفحات بعد إزالة Firefox
- Brave: متصفح أساسي مرشح؛ Arabic UI confirmed.
- Chrome: احتفظ به مؤقتاً للمقارنة/التوافق، وبياناته الكبيرة 2.76GB؛ لا حذف أو تنظيف دون مراجعة profile.
- Edge: احتفظ به مؤقتاً؛ بيانات 0.75GB؛ لا حذف.
- WebView2 Runtime: احتفظ به.
- لا نضيف متصفحات أو extensions كثيرة قبل اختبار Brave.
- بعد إزالة Firefox: اختبار Brave مع GitHub وChatGPT وNotion وArena، أدوات DevTools، الإضافات، الأداء والذاكرة، وتحقق التحديثات.
- لا تثبت إضافات من مصادر مجهولة ولا تمنح extensions tokens أو صلاحيات واسعة بلا مراجعة.
- أولوية المستخدم للمتصفح: شامل (واجهة، مزايا، تطوير، خصوصية)، لا يشترط open-source، وتصميم modern. شرط واجهة العربية مهم؛ Vivaldi استُبعد بسبب غياب العربية في النسخة التي جُربت.

## جرد البرامج/المساحة والملاحظات الأخرى
- C: كان محدود المساحة (حوالي 13.36 GB free في قياس سابق)، ثم بعد حذف Codex زاد إلى 15.48 GB عشري وفق قياس 2026-11-09؛ لا ننظف عشوائياً.
- Docker Desktop data نحو 9.61GB، Docker مغلق وقت فحص سابق، لا prune أو حذف VHDX.
- npm cache نحو 1.395GB؛ لا تنظيف دون قرار.
- Adobe ARM نحو 1.002GB، ثلاثة ملفات tmp كبيرة؛ لا حذف قبل تحقق.
- Codex وبياناته المحلية حُذفت بموافقة المستخدم بتاريخ 2026-11-09: `%LOCALAPPDATA%\\OpenAI\\Codex` و`%USERPROFILE%\\.codex`; لا تحذف parent OpenAI أو منتجات أخرى.
- Chrome User Data نحو 2.78GiB، Profiles 3 و5، Service Worker/CacheStorage كبيرة؛ لم يُنظف أي شيء.
- Spotify site data حُذف من Chrome بواسطة المستخدم في 2026-11-09؛ لم يُقَس reclaim.
- Windows Update: NoVirusThanks Win Update Stop v1.4 موجود، خدمة WinUpdStopSvc Automatic/LocalSystem. الوثائق المرفقة بالبرنامج تؤكد أنه يعطّل تحديثات Windows ويعيد تعطيلها تلقائياً. المستخدم وافق سابقاً على استئناف التحديثات، لكن لا يوجد توثيق أن البرنامج أزيل أو أن التحديثات اكتملت. لا تغيّر service أو uninstall دون موافقة منفصلة.
- Windows Update بحث يدوي سابق نجح؛ أخطاء متقطعة مسجلة. لا تعتبر التحديثات مكتملة.

## خارطة العمل
1. إنهاء خطوة حذف Firefox والتحقق وتوثيقها.
2. جرد Brave (version، الحجم، profile/data، language، update state) وتهيئته.
3. مراجعة extensions المرشحة؛ تثبيت تدريجي، ابدأ Refined GitHub بعد فحص المصدر والصلاحيات، ثم React DevTools إذا كان React development يحتاجه.
4. اختبار Brave على مواقع المستخدم ومهام التطوير.
5. مراجعة قرار Chrome/Edge لاحقاً بناء على توافق وبيانات وأداء، دون إزالة تلقائية.
6. استكمال Software Inventory وبقية مراحل الجهاز وفق SYSTEM-PROFILE.

## آخر مزامنة GitHub
- `docs/system/SYSTEM-PROFILE.md` أُضيف إليه قسم مراجعة المتصفحات واعتماد Brave بتاريخ 2026-11-20.
- Commit: `a6486a455e1d0a558a4e6aef044e2b109281ced5`.
- هذا الملف نفسه هو handoff الجديد، ويُنشأ على `main`.


## متابعة المحادثة الجديدة — 2026-11-20
- المستخدم أرسل نص أمر التحقق من إزالة Firefox، لكن لم يتضمن ناتج التنفيذ. لا تعتبر Firefox removed أو مساحة C محدّثة حتى يصل الناتج.
- إذا لم تتم الإزالة بعد: أغلق Firefox ثم Windows Settings > Apps > Apps & features > Mozilla Firefox (x64 ar) > Uninstall. لا تحدد حذف بيانات المستخدم/Profile ولا تحذف مجلد Mozilla يدوياً.
- بعد الإزالة، اطلب ناتج فحص Registry/process/Free C من الأمر السابق؛ تحقق من Installed=False وRunning=False، ووثّق مساحة C الحالية. لا تنسب كامل تغير المساحة إلى Firefox.
- Brave: مثبت، واجهة العربية مؤكدة عملياً، وهو المتصفح المرشح الأساسي. لم يُجرَ بعد اختبار مواقع GitHub/ChatGPT/Notion/Arena أو جرد الإضافات والحجم/الذاكرة.
- لا تُزل Chrome أو Edge، ولا Edge WebView2 Runtime. بيانات Chrome وEdge ما زالت غير مفحوصة للحذف.

## أحدث تحديث للحالة — 2026-11-20

هذا التحديث يتقدم على أي تعليمات أقدم داخل هذا الملف إذا تعارضت معه:

- Firefox: لا يظهر في سجلات Uninstall أو العمليات في فحص 2026-11-20، لكن مجلد بيانات Firefox الشخصي `%APPDATA%\\Mozilla\\Firefox` ما زال موجوداً. لا تحذفه.
- Vivaldi: لا يظهر في سجلات Uninstall، ومسارات تثبيته المعتادة التي فُحصت غير موجودة، ولا تظهر عملية Vivaldi. الإزالة مرجحة بقوة ضمن نطاق الفحص.
- Brave 158.1.100.58 مثبت بواجهة عربية؛ المستخدم أكد نجاح اختبارات مواقع العمل وDevTools، وطلب تجاوز التجهيز. لا تثبت إضافات دون طلب منفصل.
- Chrome 156.0.8078.82 وEdge 152.0.4191.66 باقيان مثبتين بحسب الجرد. Edge WebView2 Runtime 152.0.4191.66 يجب الإبقاء عليه.
- C: آخر قياس 12.85 GiB حرة من 108.45 GiB إجماليًا.
- تمت قراءة ملفات المستودع الثلاثة كاملة من `main`. شجرة المستودع تتضمن وثائق Markdown فقط، دون سكربتات أو ملفات إعداد قابلة للتنفيذ.
- أولوية المساحة التاريخية من الجرد: Docker VHDX 9.505 GB؛ Chrome User Data 2.78 GiB؛ npm-cache 1.395 GB؛ Adobe ARM نحو 1.002 GB. كل هذه قياسات قديمة من 2026-11-09 وتحتاج إعادة فحص قبل أي إجراء. Docker كان مغلقاً، ومحركه غير متاح وقت الفحص.
- ملف `SYSTEM-PROFILE.md` هو المرجع التفصيلي الأساسي؛ `HANDOFF-2026-11-20.md` أحدث من هذا الملف وكان متضمناً فحص إزالة المتصفحات قبل نجاح Brave. استخدم التحديثات اللاحقة في الملفات الثلاثة عند وجود تعارض مع النص التاريخي القديم.


## أحدث تحديث — Windows Update وNoVirusThanks (2026-11-20)

هذا القسم يتقدم على الملاحظات القديمة داخل الملف التي تفيد بأن اكتمال تثبيت التحديثات لم يتأكد:

- المستخدم أفاد الآن بأن تحديثات Windows اكتملت. يُسجل ذلك كإفادة المستخدم؛ لم يصل ناتج Get-HotFix منفصل.
- الخدمات حسب آخر مخرجات PowerShell: BITS Running/Automatic؛ CryptSvc Running/Automatic؛ wuauserv Running/Manual؛ WinUpdStopSvc Running/Automatic.
- WinUpdStopSvc يعمل تلقائياً من: `C:\Program Files\NoVirusThanks\Win Update Stop\WinUpdStopSvc.exe`.
- Authenticode Status = Valid، Signer = NoVirusThanks Company Srl (support@novirusthanks.org).
- وفق FAQ الرسمي، يبقي البرنامج خدمته لتعيد تعطيل Windows Updates تلقائياً إذا أعاد Windows تفعيلها بعد reboot أو مرور الوقت؛ ويمكن إعادة التفعيل من واجهة البرنامج باختيار Enable: https://www.winupdatestop.com/faqs/
- واجهة البرنامج لم تُفحص بعد، لذلك لا نعرف هل حالته الحالية Enabled أم Disabled.
- لا توجد تغييرات على الجهاز. الخطوة التالية قراءة الحالة من واجهة البرنامج فقط دون الضغط على Enable/Disable. أي تغيير أو إزالة يحتاج موافقة المستخدم.


## أحدث تحديث — حالة واجهة NoVirusThanks (2026-11-20)

هذا القسم يتقدم على تحذير التسليم السابق الذي اعتبر استمرار التحديثات التلقائية غير محسوم بسبب بقاء الخدمة:

- لقطة الشاشة التي أرسلها المستخدم من NoVirusThanks Win Update Stop v1.4 تعرض العبارة الخضراء **Windows Updates are enabled**.
- حالة البرنامج المعروضة الآن: Enabled. لم يتم الضغط على أي زر في الواجهة.
- خدمة WinUpdStopSvc لا تزال Running/Automatic حسب PowerShell، لكن وجودها وتشغيلها لا يعنيان أنها تعطل التحديثات في الوضع الحالي. FAQ البرنامج يوضح أن الخدمة تعيد فرض التعطيل إذا كان المستخدم قد اختار Disable ثم أعاد Windows تفعيل التحديثات: https://www.winupdatestop.com/faqs/
- لا حاجة لإيقاف الخدمة أو إزالة البرنامج بسبب حالتها وحدها؛ لا يوجد دليل في الصورة على تعطيل التحديثات حالياً.
- يمكن لاحقاً قراءة حالة Windows Update من إعدادات Windows كتحقق مستقل، دون تغيير أي إعداد.
- لم تُجرَ أي تغييرات على الجهاز.


## أحدث حالة مؤكدة لصفحة Windows Update وESU — 2026-11-20

هذا القسم يتقدم على الملاحظات السابقة التي لم يكن لديها تحقق من صفحة Windows Update:

- لقطة المستخدم من Windows Settings > Update & Security > Windows Update تعرض **«لقد حصلت على التحديث»**، وآخر تحقق اليوم الساعة 6:58 صباحاً.
- لا تظهر تحديثات معلقة أو مطالبة بإعادة التشغيل في الصورة.
- أسفل الصفحة يظهر إشعار تسجيل الكمبيوتر في Extended Security Updates (ESU).
- Microsoft توضح أن ESU للمستهلكين يقدّم تحديثات الأمان الحرجة والهامة حتى 12 أكتوبر 2027، ولا يتضمن تحديثات الميزات أو الدعم الفني الاعتيادي:
  - https://www.microsoft.com/en-US/windows/extended-security-updates
  - https://www.microsoft.com/en-us/windows/end-of-support
- الحالة تسجل كما عرضتها الواجهة لحظة التصوير؛ لا تضمن وحدها تثبيت التحديثات المستقبلية تلقائياً.
- واجهة NoVirusThanks السابقة عرضت أيضاً Windows Updates are enabled. خدمة WinUpdStopSvc لا تزال Running/Automatic، لكن لا يوجد دليل حالي على أنها تمنع التحديثات.
- لا توجد تغييرات أُجريت على الجهاز.


## آخر تحديث — تنظيف المشاريع والمساحة (2026-11-30)

- الهدف الحالي: تنظيف الجهاز وتحسين الأداء، مع تجنب الفحوصات التي لا تقود إلى قرار عملي.
- وافق المستخدم على حذف ثمانية مجلدات مشاريع/تنزيلات: Documents\Codex، C:\Projects\TechCompare-Pro، C:\Projects\TechCompare-Pro2، D:\Projects\WhisperSub، Downloads\super-rtl-ready، Downloads\super-rtl-v2، Downloads\FluentRead-0.0.42-ar-SA-Chrome-MV3، Downloads\FluentRead-0.0.42-ar-SA-Release-Kit.
- أكد المستخدم أن المجلدات نُقلت إلى سلة المحذوفات، ثم أكد أنه أفرغ سلة المحذوفات. سجّل الحذف النهائي بحسب إفادته.
- استُثني Downloads\.vscode صراحةً بناءً على طلب المستخدم؛ لا تحذفه حتى يتم فحصه والحصول على موافقة لاحقة.
- قراءة التخزين قبل التنظيف مباشرة: C: 11.02 GiB حرة من 108.45 GiB. بعد التنظيف: C: 12.35 GiB حرة (زيادة 1.33 GiB). D: آخر قراءة 71.26 GiB حرة من 129.8 GiB؛ لا توجد قراءة فورية سابقة للمقارنة.
- لا توجد أدلة أن حذف المشاريع بحد ذاته سرّع الجهاز؛ النتيجة المقاسة هي تحسن المساحة الحرة على C.
- أكبر ملف معروف سابقاً هو Docker WSL VHDX بحجم 9.505 GiB. لا تحذفه ولا تستخدم Docker prune أو WSL cleanup قبل سؤال المستخدم عن استخدام Docker/WSL وحفظ البيانات.
- لا تحذف قاعدة OneDrive ListSync أو ملفات Adobe المؤقتة دون فحص محدد.

الخطوة التالية الموصى بها: سؤال المستخدم هل لا يزال يستخدم Docker Desktop وWSL، ثم اختيار إجراء تنظيف آمن بناءً على إجابته. لا تطلب جرداً جديداً عاماً.

## أحدث حالة — Docker أزيل بالكامل (2026-11-30)

هذا التحديث أحدث من الملاحظات السابقة في هذا الملف التي تقول إن Docker Desktop أو بياناته ما زالت موجودة أو توصي بسؤال المستخدم قبل الإزالة.

- المستخدم وافق صراحةً على الإزالة النهائية بسبب محدودية موارد الجهاز.
- لا توجد توزيعات WSL مثبتة، ولا عمليات Docker، ولا خدمة Docker ظاهرة في الفحوص التي أرسلها المستخدم.
- أزيل `C:\Program Files\Docker`، ثم أزيلت مجلدات `%LOCALAPPDATA%\Docker` و`%APPDATA%\Docker` و`%USERPROFILE%\.docker`.
- التحقق النهائي: `Test-Path = False` للمسارات الأربعة أعلاه، بما فيها `%ProgramFiles%\Docker`.
- كان مجلد `.docker` يحتوي إضافات Docker/Buildx/Compose/Scout/DHI، بحجم جرد 236.45 MB. مجلد Local احتوى سجلات وملفات مؤقتة بحجم 14.88 MB، وRoaming نحو 0.08 MB.
- فحص `%LOCALAPPDATA%\Docker\wsl` لم يجد ملفات؛ لا توجد توزيعات WSL مسجلة. لم تُعطّل ميزة WSL في Windows.
- آخر قياس متاح أثناء عملية الإزالة: C: مساحة حرة 25.45 GB؛ القياس سبق حذف مجلدات بقايا المستخدم الثلاثة، ولا توجد قراءة بعد التنظيف النهائي. لا تنسب فرق المساحة كاملاً إلى Docker.
- حجم قرص Docker WSL السابق قُدّر بنحو 9.54 GB، لكن لا يوجد قياس مباشر يثبت مقدار المساحة المستعادة منه.
- لا تعاود تثبيت Docker أو تشغيله ضمن خطة الصيانة الحالية. لا تستخدم `docker system prune` أو `wsl --unregister`.

المرجع التفصيلي: `docs/system/SYSTEM-PROFILE.md`، قسم إزالة Docker بتاريخ 2026-11-30.



## أحدث متابعة — مشروع التحكم بواجهة Windows (2026-12-15)

- اختير **Interpreter Workstation** من Open Interpreter ليكون أول تطبيق يُختبر للتحكم الفعلي بواجهة Windows. هذا هو الاسم الرسمي للتطبيق الرسومي؛ لا تخلطه مع Open Interpreter CLI.
- ملف المشروع التفصيلي: `docs/projects/WINDOWS-COMPUTER-USE-AGENT.md`.
- المستودع الرسمي: https://github.com/openinterpreter/interpreter-workstation
- توثيق Desktop: https://www.openinterpreter.com/docs/desktop
- الإصدار الأحدث الذي تم التحقق منه في صفحة الإصدارات بتاريخ 2026-12-15: v0.2.281 (تاريخ النشر 2026-12-14).
- ملف Windows x64: `Interpreter-win-x64-0.2.281.exe`، حجمه المنشور 447 MB.
- SHA-256 المنشور: `8e8bd7aaf22bc165b12e3cd485fc0e26abfc79eb47a91d2d8d46289fa70716cd`.
- مصدر Workstation مرخص Apache-2.0. مكونات submodules لها تراخيصها وشروطها المنفصلة.
- المستخدم لم يؤكد تنزيل الملف؛ لم يُفحص SHA-256 محلياً أو Authenticode، ولم يبدأ التثبيت أو إعداد النموذج أو الاختبار. **لا تسجل التطبيق ضمن البرامج المثبتة.**
- الجهاز المرجعي: Windows 10 Pro Build 19045، i5-7300U، RAM 8GB. توثيق المنتج يذكر Windows، لكن الحد الأدنى الدقيق للإصدار لم يتحدد من صفحة التثبيت؛ التوافق الفعلي يحتاج تحققاً بعد التنزيل.
- يمكن ربط التطبيق بنموذج محلي عبر Ollama أو LM Studio دون رسوم API، لكن أداء النماذج المحلية على 8GB غير مضمون. مزودات السحابة قد تتطلب API key وتكلفة.
- ابدأ بعد التنزيل بفحص SHA-256 وموقّع Authenticode؛ لا تشغّل الملف إذا لم يتطابق أو ظهرت مشكلة توقيع.
- بعد التثبيت: Workspace تجريبي محدود، سياسة موافقات Ask، ثم اختبار Notepad فقط. لا تستخدم صلاحيات Administrator ولا تختبر على حسابات أو ملفات شخصية.
- مراجع الخصوصية/الأمان والنماذج: https://www.openinterpreter.com/docs/desktop/faq ، https://www.openinterpreter.com/docs/desktop/workspaces ، https://www.openinterpreter.com/docs/desktop/approvals ، https://www.openinterpreter.com/docs/desktop/models.



### تحقق المثبّت المحلي — 2026-12-15

أكد المستخدم تنزيل `Interpreter-win-x64-0.2.281.exe` وإرسال نتائج الفحص المحلي:
- الحجم: 446.78 MB.
- SHA-256: `8E8BD7AAF22BC165B12E3CD485FC0E26ABFC79EB47A91D2D8D46289FA70716CD`؛ `HashMatch=True` ومطابق للقيمة المنشورة.
- Authenticode: `Valid`.
- الموقّع: `CN=OPEN INTERPRETER INC., O=OPEN INTERPRETER INC.`.
- النتيجة: اجتاز الملف فحص تطابق البصمة وصحة التوقيع. هذه الفحوص لا تعني ضمان خلو البرنامج من كل المخاطر.
- **لم يبدأ التثبيت بعد**؛ لا تسجله كبرنامج مثبت. الخطوة التالية مراجعة خيارات المثبّت وتشغيله دون صلاحيات مسؤول ما لم تظهر ضرورة مبررة، ثم إنشاء Workspace تجريبي محدود وضبط الموافقات على Ask.

التفاصيل في `docs/projects/WINDOWS-COMPUTER-USE-AGENT.md`.


## تسليم محدث — Interpreter Workstation بعد الإعداد الأولي — 2026-12-15

**الحالة الحالية المؤكدة:** Interpreter Workstation v0.2.281 مثبت ويعمل؛ تسجيل الدخول إلى ChatGPT نجح. هذا التحديث يتقدم على المقاطع الأقدم التي تقول إن التثبيت أو الدخول لم يبدأ.

### إعدادات التطبيق التي أبلغ عنها المستخدم
- General: Experience Advanced؛ Launch at startup Off؛ Language English؛ Review agent edits On؛ Share usage analytics Off؛ Custom Instructions فارغ.
- Workspace → Permissions: Auto-install tools Off؛ Local servers Off؛ View files Current folder؛ Change files Ask first؛ Inspect apps Ask first؛ Control apps Ask first؛ لا توجد App rules؛ Network On.
- Accessibility وScreen Recording مُنحتا في معالج الإعداد، ومفتاح Ctrl+Space جاهز.
- Chrome extension غير مثبتة وغير متصلة؛ ملفات تعريف المتصفح لم تُربط. لم يتم استيراد Plugins/Skills.
- النموذج المعروض بعد تسجيل الدخول: GPT-6-Luna؛ لم يُختبر تنفيذ مهمة أو تُتحقق حدود النموذج بعد.

### ملاحظة خطأ الدخول 10013
- فحوص المستخدم كشفت نطاق منافذ TCP مستثنى 1377–1476 يشمل 1455 و1457، وفشل TcpListener على المنفذين. WinNAT كان Running وHyper-V Default Switch بحالة Up؛ WSL لا توجد به توزيعات.
- بعد تنفيذ المستخدم Restart-Service -Name WinNAT -Force من PowerShell مرتفع الصلاحية، أظهر WinNAT Running، ثم أكد المستخدم نجاح تسجيل الدخول. العلاقة السببية محتملة لكنها غير مثبتة؛ لا تكرر إيقاف/تشغيل WinNAT ولا تغيّر نطاقات المنافذ ما دام الدخول يعمل.

### الخطوة التالية
التحقق من مسار My Workspace وحدوده أولاً. لا تفتح مجلد المستخدم أو كامل القرص. بعد التأكد، نفّذ اختباراً واحداً بسيطاً وغير حساس مع إبقاء Change files وInspect apps وControl apps على Ask first. لا تقِس الأداء إلا أثناء اختبار فعلي، ولا تربط Chrome أو تضف أدوات دون حاجة.

المرجع التفصيلي: docs/projects/WINDOWS-COMPUTER-USE-AGENT.md.


## تسليم محدث — Interpreter Workstation — 2026-12-16

آخر تحديث للاختبارات: Workspace والملفات واكتشاف التطبيقات نجحت؛ التحكم الفعلي لم يُختبر/يُحسم.

### الحالة
- View files = Anywhere (بموافقة المستخدم، بعد خطأ Windows sandbox المتعلق بقراءة root).
- Change files = Ask first؛ Inspect apps = Ask first؛ Control apps = Ask first.
- Network = On؛ Auto-install tools = Off؛ Local servers = Off.
- Workspace: `C:\Users\USER\Documents\My Workspace`.
- إنشاء وقراءة `Interpreter-Test\test.txt` نجحا.
- `list_apps` اكتشف Notepad وExplorer وChrome وBrave وmsedgewebview2 وTextInputHost.
- `get_app_state` نجح في بعض المحاولات، دون توثيق النتيجة التفصيلية لحالة Notepad.
- بعض أوامر CLI فشلت بسبب تنسيق الاقتباس/المسار؛ ملفات التشغيل موجودة، فلا تعمم أن CLI معطل.
- لم يثبت التحكم الفعلي في نافذة أو استخدام الفأرة/الكيبورد.
- لا ترفع logs الخام ولا أي tokens أو أسرار اتصال.

### الخطوة التالية
انتظار رد Interpreter على طلب فحص Notepad دون تنفيذ نقر أو كتابة أو ضغط مفاتيح. راجع أي بطاقة إذن ونطاقها قبل الموافقة. لا تنفذ اختبار تحكم إلا بعد تحديد الفعل المطلوب وموافقة المستخدم الصريحة.

## تسليم محدث — Interpreter Workstation / Notepad control passed — 2026-12-16

- نقطة التوقف السابقة حُسمت: نجح اختبار التحكم الفعلي في Notepad.
- list_apps وget_app_state نجحا؛ أداة الحالة قرأت نافذة Notepad وعناصرها.
- عند استدعاء type_text مع Control apps = Ask first ظهرت مطالبة النظام؛ اختار المستخدم Allow once.
- نجحت الكتابة وأكد المستخدم ظهور Interpreter Control Test - 123 في المفكرة.
- لم يُحفظ الملف ولم تُستخدم أداة تحكم أخرى ضمن الاختبار.
- ملاحظتان غير محلولتين: لقطة الشاشة معكوسة أفقياً حسب إفادة المستخدم، والنص العربي في مخرجات app_state مشوّه رغم وضوحه في اللقطة بحسب المستخدم.
- أبقِ Control apps = Ask first، ولا تمنح إذناً دائماً. لا حاجة لإعادة اختبار الكتابة.

الخطوة التالية: اختيار قدرة واحدة تالية لاختبارها وتوثيقها، مع تجنب الفحوصات العامة المتكررة. لا ترفع سجلات خام أو tokens.



## نقطة التوقف — Interpreter Workstation / Brave Browser — 2026-12-16

- Brave ظهر في فحص Interpreter كـ Detected فقط، وليس Connected؛ لم تتوفر قراءة حالة نافذة أو عناصر صفحة.
- اكتشاف Brave عبر Desktop list_apps سابقاً لا يعني أن Browser Integration متصل.
- الإضافة المحتملة: Interpreter Chrome Extension، مستودعها https://github.com/openinterpreter/interpreter-extension. تستخدم chrome.debugger وتتيح إمكانات Playwright للتفاعل؛ ليست قراءة فقط.
- سياسة Read-only في Workstation منفصلة عن صلاحية الإضافة، ولم يثبت أنها تعطل كل مسارات التحكم.
- لم يحدث تثبيت أو منح Debugger أو ربط تبويب أو تغيير إعدادات.
- المستخدم طلب التوقف. لا تستأنف أي فحص أو تثبيت إلا بطلب جديد صريح.

التفاصيل في docs/projects/WINDOWS-COMPUTER-USE-AGENT.md.
