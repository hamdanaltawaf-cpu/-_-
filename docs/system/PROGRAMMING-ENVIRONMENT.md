# مراجعة بيئة البرمجة

> **تاريخ الفحص:** 2026-12-22  
> **الطريقة:** PowerShell، أوامر قراءة فقط.  
> **المصدر:** مخرجات الفحص التي أرسلها المستخدم.

## النتيجة التنفيذية

بيئة Python وNode.js وNVM وVisual Studio Code مثبتة وتعمل وفق الأوامر والإصدارات التي أظهرها الفحص. لا توجد حاجة مثبتة لإزالة أي من الأدوات الأربع حالياً. لا تغييرات أُجريت على الجهاز.

## الجرد الحالي

| الأداة | الإصدار | المسار/الملاحظة | النتيجة |
|---|---:|---|---|
| Python | 3.13.14 (64-bit) | `C:\Users\USER\AppData\Local\Programs\Python\Python313\python.exe` | يعمل؛ هو المسار الذي أعاد `python --version` |
| Python Launcher | 3.13 | `C:\Users\USER\AppData\Local\Programs\Python\Launcher\py.exe` | مثبت؛ `py -0p` يعرض Python 3.13.14 كالإصدار الافتراضي |
| Python WindowsApps alias | — | `C:\Users\USER\AppData\Local\Microsoft\WindowsApps\python.exe` | ظهر كمسار إضافي في Get-Command؛ لا يثبت وجود تثبيت Python ثانٍ، والأمر الحالي يصل إلى Python المثبت |
| Node.js | 24.16.0 | `C:\nvm4w\nodejs\node.exe` | الإصدار النشط ويعمل |
| npm | 11.13.0 | `C:\nvm4w\nodejs\npm.ps1` وملفات التشغيل المصاحبة | يعمل مع مسار Node المُدار بواسطة NVM |
| NVM for Windows | 1.2.2 | `C:\Users\USER\AppData\Local\nvm\nvm.exe` | مثبت ويعمل |
| Visual Studio Code | 1.143.1 x64 | `C:\Users\USER\AppData\Local\Programs\Microsoft VS Code\` | مثبت؛ أمر `code` متاح والاختصار يوجّه إلى `Code.exe` |

## تفاصيل Python

- `py -0p` أظهر إصداراً واحداً: Python 3.13.14، وهو الافتراضي.
- سجل Windows مكونات Python 3.13.14: Core Interpreter وExecutables وStandard Library وpip Bootstrap وDevelopment Libraries وDocumentation وTcl/Tk Support وTest Suite، إضافة إلى Add to Path وPython Launcher.
- هذه مكونات تثبيت واحد وليست إصدارات Python مستقلة.
- مجلد `WindowsApps` ظهر كمسار أمر إضافي فقط؛ لا حاجة لتعطيل App Execution Alias ما دام `python --version` يصل إلى الإصدار المقصود.

## تفاصيل Node.js وNVM

- NVM for Windows: `1.2.2`.
- `nvm list` أظهر إصدار Node واحداً فقط: `24.16.0`، مع علامة أنه المستخدم حالياً.
- `nvm current` أكد `v24.16.0`.
- `NVM_HOME`: `C:\Users\USER\AppData\Local\nvm`.
- `NVM_SYMLINK`: `C:\nvm4w\nodejs`.
- Node وnpm يعملان من مجلد `NVM_SYMLINK`؛ لا يوجد دليل على تثبيت Node مستقل آخر في هذا الفحص.

## PATH — نتيجة التكرار

- مسار `NVM_HOME` ظهر **مرتين** في PATH الفعّال.
- مسار `NVM_SYMLINK` ظهر **مرة واحدة** فقط.
- مسارات Python الظاهرة: مجلد Python313 وScripts وLauncher؛ لم يُظهر الفحص تكرارها.
- فحص `$env:Path` يعرض PATH الفعّال المدمج، ولا يحدد وحده هل التكرار مصدره User PATH أم System PATH.
- **التوصية:** لا تعدّل PATH الآن. عند تنفيذ تحسين لاحق، حدد مصدر الإدخال المكرر أولاً ثم أزل التكرار من موضعه الصحيح مع إعادة اختبار `nvm`, `node`, و`npm`.

## اختصارات سطح المكتب ذات الصلة

- `IDLE (Python 3.13 64-bit).lnk` يشير إلى `pythonw.exe` موجود.
- `nvm.lnk` يشير إلى `nvm.exe` موجود.
- `Python 3.13 Manuals (64-bit).lnk` يشير إلى صفحة المساعدة المحلية الموجودة.
- `Python 3.13 Module Docs (64-bit).lnk` يشير إلى `python.exe` الموجود.
- `Uninstall nvm.lnk` يشير إلى `unins000.exe` الموجود؛ لا تشغّله ما دام NVM مطلوباً لإدارة Node.
- `Visual Studio Code.lnk` يشير إلى `Code.exe` الموجود.
- ظهر أيضاً اختصار باسم `python-3.13.14-amd64.exe - اختصار.lnk` وهدفه موجود في `D:\عشوائي\python-3.13.14-amd64.exe`. هذا يبدو ملف تثبيت Python منفصلاً عن المفسّر المثبت. ظهوره يتعارض مع إفادة سابقة بحذف الاختصار؛ أحدث فحص هو الذي يُعتمد مؤقتاً: الاختصار والهدف ظاهران. لا تشغّل ملف التثبيت ولا تحذفه حتى يتضح هل تريد الاحتفاظ بنسخة المثبت.

## قرارات الإدارة

### الاحتفاظ

1. **Python 3.13.14 وPython Launcher:** احتفظ بهما؛ الفحص أكد عملهما ووجود تثبيت منظم بمكوناته.
2. **NVM 1.2.2 وNode.js 24.16.0 وnpm 11.13.0:** احتفظ بها؛ NVM يدير إصدار Node النشط بنجاح.
3. **Visual Studio Code 1.143.1:** احتفظ به مؤقتاً؛ لا توجد مشكلة تقنية في التثبيت. قرار الاستغناء عنه يعتمد على استمرار الحاجة إليه.
4. **اختصارات Python وNVM وVS Code:** أهدافها موجودة؛ لا حاجة لإزالتها تقنياً.

### تحسين موصى به، وليس تغييراً منفذاً

- معالجة تكرار `NVM_HOME` في PATH بعد تحديد هل يوجد في User PATH وSystem PATH معاً.
- الاحتفاظ بإصدار Node واحد حالياً مناسب ما دام هو الإصدار الذي تستخدمه؛ لا تثبت إصدارات أخرى لمجرد وجود NVM.
- اختصارا Manuals وModule Docs اختياريان من ناحية ترتيب سطح المكتب، لكن لا يسبب وجودهما مشكلة تشغيلية.
- اختصار مُثبّت Python والملف الموجود على D: قرار مستقل عن Python المثبت؛ يُحتفظ بهما حتى يقرر المستخدم إن كان يريد الاحتفاظ بنسخة التثبيت.

## ما لم يُفحص

- لم يُفحص محتوى مشاريع Python أو Node أو حزمها.
- لم تُراجع إضافات VS Code أو إعداداته أو المجلدات الشخصية؛ لم يكن ذلك ضمن نطاق هذه المرحلة.
- لم يُحدد مصدر تكرار NVM_HOME داخل User PATH أو System PATH.
- لم تُراجع سلامة توقيع ملف تثبيت Python الموجود على D:.

## إغلاق المرحلة

**اكتملت مراجعة الأساس التشغيلي للأدوات الأربع.** لا توجد إزالة أو تثبيت أو تعديل PATH أو إعدادات في هذه المرحلة. النتائج والتوصيات أعلاه تكفي لاتخاذ قرار إداري دون فحوص إضافية الآن.
